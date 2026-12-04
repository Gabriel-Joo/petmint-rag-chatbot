# 동시 접속 측정 (운영판, 2026-12-04)

09번 5절 체크 항목 「세션 3개 동시 질문: 수신이 막히지 않고 토큰이 섞이지 않는지」를 운영판(`https://petmint.ronanlab.dev`)에서 잰 기록이다. TODO petmint-49.

## 어떻게 쟀나

- 체험 로그인(공개, 비밀번호 없음) 계정 셋(E2001003, E2009021, E2013007)으로 각각 로그인해 세션을 하나씩 열었다. 화면을 쓰는 사람과 같은 길(`POST /api/auth/demo` → `POST /api/sessions` → `wss://…/ws/chat/{session_id}`)이다
- WebSocket 셋을 먼저 다 연 뒤 같은 순간(`asyncio.Barrier`)에 질문을 보냈다. 세션마다 질문 주제를 다르게 해 답이 섞이면 글로 드러나게 했다
- 클라이언트가 메시지마다 도착 시각과 `turn_id`를 적었다. 시각은 시작 기준 초, 「서버」 칸은 `done`이 알려 준 서버 쪽 값(ms)이다
- 시험 턴은 운영 DB 턴 로그에 체험 계정의 턴으로 남는다(보통 방문자와 같다). 지우지 않았다
- 스크립트는 맨 아래에 있다

## 결과

| 라운드 | 세션 | 모드 | 질문 | 첫 토큰(s) | 끝(s) | 서버 첫 토큰 / 전체(ms) |
|---|---|---|---|---|---|---|
| A (처음, 모델이 내려가 있었음) | 0 | 업무특화(강아지) | 보험료 연체 | 6.07 | 7.53 | 5555 / 6970 |
| | 1 | 업무특화(강아지) | 청구 서류 | 4.29 | 4.60 | 3796 / 4097 |
| | 2 | 업무특화(고양이) | 계약 전 알릴 의무 | 4.97 | 5.41 | 4496 / 4926 |
| S1 (혼자, 기준값) | 0 | 업무특화(강아지) | 보험료 연체 | 0.87 | 1.56 | 338 / 1012 |
| A2 (A 다시) | 0 | 업무특화(강아지) | 보험료 연체 | 2.77 | 3.43 | 2192 / 2830 |
| | 1 | 업무특화(강아지) | 청구 서류 | 2.14 | 2.50 | 1599 / 1928 |
| | 2 | 업무특화(고양이) | 계약 전 알릴 의무 | 1.42 | 1.83 | 863 / 1262 |
| B (모드 섞음) | 0 | 업무특화(강아지) | 보험료 연체 | 17.90 | 18.65 | 17366 / 18095 |
| | 1 | 사내규정 | 출장비 정산 | 12.46 | 13.86 | 11966 / 13355 |
| | 2 | 일반 | 서울-부산 KTX | 9.00 | 12.22 | 8479 / 11684 |

질문은 모두 0.39~0.44초에 나갔다(로그인과 세션 생성은 그 전에 끝냄).

## 판정

- **토큰이 섞이지 않는다: 맞다.** 10턴 모두 세션마다 `turn_id`가 하나였고 세션끼리 겹친 `turn_id`는 0이었다. 답 글도 모두 자기 질문 주제였다(연체 → 납입최고, 서류 → 청구서·영수증, 알릴 의무 → 해지, 출장비 → 별표1 금액, KTX → 열차 설명)
- **수신이 막히지 않는다: 맞다.** 세 연결 모두 질문을 받고 검색 결과(`sources`)를 1.5초 안에 보냈다(A2, B). 10턴 모두 `done`으로 끝났고 `error`와 시간 초과는 없었다
- **생성은 한 번에 하나씩 돈다.** 네 라운드 모두 세 답의 토큰이 흐른 구간이 한 번도 겹치지 않았다. 한 답이 끝나야 다음 답의 첫 토큰이 왔다. 그래서 세 명이 같이 물으면 마지막 사람은 앞 두 답이 끝날 때까지 기다린다(같은 모델끼리 A2에서 마지막 첫 토큰 2.8초, 혼자일 때 0.9초)
- **모드가 섞이면 더 기다린다.** B에서 일반과 사내규정(원본 `tri-7b`)과 업무특화(LoRA 모델)가 한꺼번에 오자 업무특화 첫 토큰이 17.9초였다. 측정 뒤 `ollama ps`에 모델이 하나(`kabyul-tri-7b-rag1-rebuild4-ckpt462`, 9.1 GB, CPU/GPU 9%/91%)만 올라가 있었다. 두 모델이 VRAM에 같이 있지 못해 모드가 바뀔 때마다 모델을 바꿔 올리는 것으로 보인다(교체 시간을 따로 재지는 않았다)
- A의 첫 토큰 4~6초는 시작 전 `ollama ps`가 비어 있어 모델을 올리는 시간이 들어간 값이다

## 이 측정이 보지 않은 것

- 같은 상담원이 탭 셋을 연 경우(이번에는 계정 셋). 서버는 세션마다 따로 연결을 받으므로 다르지 않을 것으로 보지만 재지 않았다
- 셋보다 많은 동시 접속, 오래 이어지는 부하
- `OLLAMA_NUM_PARALLEL`은 여전히 설정이 없다(Ollama 0.34.0 기본값). 동시 생성 수를 늘릴지는 petmint-50에서 VRAM과 함께 본다

## 스크립트

`python3 concurrency.py <라운드> <모드,모드,모드>`. 체험 로그인은 같은 IP에서 15분에 30번, 체험 질문은 방문자마다 1분에 10번까지다(13번 2-4절).

```python
"""운영판 동시 접속 시험 — 체험 로그인 셋, 세션 셋, 같은 순간 질문.
쓰는 법: python3 concurrency.py <라운드이름> <모드A,모드B,모드C>
원자료(메시지마다 도착 시각, turn_id)는 같은 폴더 run_<라운드>.json"""
import asyncio, json, sys, time
from pathlib import Path
import httpx, websockets

BASE = "https://petmint.ronanlab.dev"
WSBASE = "wss://petmint.ronanlab.dev"
EMPS = ["E2001003", "E2009021", "E2013007"]
Q = {
    "업무특화": ["보험료를 제때 못 내면 계약은 어떻게 되나요?",
              "보험금을 청구할 때 어떤 서류가 필요한가요?",
              "계약 전 알릴 의무를 어기면 어떻게 되나요?"],
    "사내규정": ["경조휴가는 며칠까지 쓸 수 있나요?",
              "출장비는 어떻게 정산하나요?",
              "징계의 종류에는 무엇이 있나요?"],
    "일반": ["파이썬에서 리스트와 튜플의 차이를 설명해 줘.",
            "광합성이 무엇인지 짧게 설명해 줘.",
            "서울에서 부산까지 KTX로 얼마나 걸려?"],
}


async def prepare(i, emp, mode):
    c = httpx.AsyncClient(base_url=BASE, timeout=30)
    r = await c.post("/api/auth/demo", json={"employee_id": emp}); r.raise_for_status()
    body = {"mode": mode}
    pet = None
    if mode == "업무특화":
        cs = (await c.get("/api/customers")).raise_for_status().json()
        cust = cs[i]
        pet = cust["pets"][0]
        body["customer_id"] = cust["customer_id"]
    s = (await c.post("/api/sessions", json=body)).raise_for_status().json()
    cookie = "; ".join(f"{k}={v}" for k, v in c.cookies.items())
    return dict(i=i, emp=emp, mode=mode, client=c, session=s["session_id"], cookie=cookie,
                pet_id=pet["pet_id"] if pet else None, species=pet["species"] if pet else None,
                question=Q[mode][i])


async def run(p, barrier, t0):
    msgs = []
    async with websockets.connect(f"{WSBASE}/ws/chat/{p['session']}",
                                  additional_headers={"Cookie": p["cookie"]}, open_timeout=30) as ws:
        await barrier.wait()
        q = {"type": "question", "text": p["question"]}
        if p["pet_id"]:
            q["pet_id"] = p["pet_id"]
        sent = time.monotonic() - t0
        await ws.send(json.dumps(q, ensure_ascii=False))
        while True:
            try:
                raw = await asyncio.wait_for(ws.recv(), 300)
            except asyncio.TimeoutError:
                msgs.append({"t": time.monotonic() - t0, "type": "TIMEOUT"}); break
            m = json.loads(raw); m["t"] = time.monotonic() - t0
            msgs.append(m)
            if m["type"] in ("done", "error", "clarify"):
                break
    return dict(sent=sent, msgs=msgs)


async def main(name, modes):
    preps = await asyncio.gather(*(prepare(i, e, m) for i, (e, m) in enumerate(zip(EMPS, modes))))
    barrier = asyncio.Barrier(len(preps))
    t0 = time.monotonic()
    res = await asyncio.gather(*(run(p, barrier, t0) for p in preps))
    out = []
    for p, r in zip(preps, res):
        await p["client"].aclose()
        ms = r["msgs"]
        toks = [m for m in ms if m["type"] == "token"]
        tids = {m.get("turn_id") for m in ms if "turn_id" in m}
        out.append(dict(i=p["i"], emp=p["emp"], mode=p["mode"], session=p["session"], species=p["species"],
                        question=p["question"], sent=round(r["sent"], 2), turn_ids=sorted(tids),
                        types=[m["type"] for m in ms if m["type"] != "token"], n_tokens=len(toks),
                        first_token=round(toks[0]["t"], 2) if toks else None,
                        last_token=round(toks[-1]["t"], 2) if toks else None,
                        end=ms[-1]["type"], end_t=round(ms[-1]["t"], 2),
                        done=next(({k: m[k] for k in ("latency_ms", "first_token_ms")} for m in ms if m["type"] == "done"), None),
                        answer="".join(m["text"] for m in toks),
                        events=[(m["type"], round(m["t"], 2)) for m in ms if m["type"] != "token"],
                        token_times=[round(m["t"], 2) for m in toks]))
    Path(__file__).with_name(f"run_{name}.json").write_text(json.dumps(out, ensure_ascii=False, indent=1))
    all_ids = [t for o in out for t in o["turn_ids"]]
    print(f"[{name}] turn_id 겹침: {len(all_ids) - len(set(all_ids))}, 세션마다 turn_id 수: {[len(o['turn_ids']) for o in out]}")
    for o in out:
        print(f"  #{o['i']} {o['mode']}({o['species']}) 보냄 {o['sent']}s 첫 토큰 {o['first_token']}s 마지막 {o['last_token']}s "
              f"끝={o['end']}@{o['end_t']}s 토큰 {o['n_tokens']} 서버 {o['done']} 흐름 {o['events']}")
        print(f"     Q: {o['question']}\n     A: {o['answer'][:160].replace(chr(10), ' ')}")
    spans = [(o["first_token"], o["last_token"]) for o in out if o["first_token"] is not None]
    if len(spans) >= 2:
        ov = max(0, min(b for _, b in spans) - max(a for a, _ in spans))
        print(f"  세 답의 토큰 스트림이 동시에 흐른 구간: {ov:.2f}s")


asyncio.run(main(sys.argv[1], sys.argv[2].split(",")))
```
