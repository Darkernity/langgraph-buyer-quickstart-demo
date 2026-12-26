# LangGraph buyer-agent quickstart — working demo

A finished, tested implementation of the buyer-agent quickstart proposed in
Hobie1Kenobi/agentic-crypto-swarm-prototype#52
(`examples/langgraph-buyer-quickstart/`): a real LangGraph `StateGraph` running
**discover → check 402 → decide** against a local mock catalog, fully offline,
with payment stubbed. This repo holds the public demo layer: run transcripts,
the sample catalog, and the interface. The full source and test suite are
delivered as a PR to the upstream repo on confirmation (see *Delivery* below).

## It runs — demo transcript

Full log in [DEMO-RUN.txt](DEMO-RUN.txt). Three of the recorded runs:

```text
$ python buyer.py
discover   city-map  {"price_cents": 250, "currency": "USD"}
check_402  {"status": 402, "item_id": "city-map", "amount_cents": 250, "currency": "USD"}
decide     accepted  (Valid challenge within both limits)
receipt    {"stub": true, "item_id": "city-map", "amount_cents": 250, "currency": "USD"}

$ python buyer.py trail-guide --budget-cents 1000
decide     refused  (Above maximum price)

$ python buyer.py city-map --budget-cents 249
decide     refused  (Over budget)
```

## Tests — 26 passed, independently re-run

Full log in [TEST-RESULTS.txt](TEST-RESULTS.txt). Coverage includes: happy-path
purchase, equality at both price limits, each limit independently, invalid
buyer limits, unknown items, missing challenge fields, malformed challenges
(wrong status type/value, non-integer / negative / NaN amounts, currency and
price mismatches), and an offline fixture that blocks socket connections for
the whole suite — the example makes zero network calls. Dependencies are
pinned exactly (`langgraph==1.3.6`, `pytest==9.2.0`, full lock in the delivered
`requirements.txt`).

## Interface

- CLI: `python buyer.py [item_id] [--budget-cents N] [--max-price-cents N]`
- Catalog: a local JSON file ([catalog.sample.json](catalog.sample.json))
  mapping item ids to `{"price_cents": int, "currency": "USD"}`.
- Challenge: an in-memory HTTP 402 dict
  `{"status": 402, "item_id": str, "amount_cents": int, "currency": "USD"}`
  produced locally by the mock seller — no HTTP server, no network.
- Outcome: `accepted` with a stub receipt
  `{"stub": true, "item_id", "amount_cents", "currency"}`, or `refused` with an
  explicit reason. No wallet, no keys, no real payment code anywhere.

## Delivery — structured to protect the buyer

The example is complete and verified. Rather than dropping the full source in
a public thread before anything is agreed, delivery works like this:

1. You review this demo layer first — transcripts, tests, interface.
2. On your confirmation, the complete source + tests land as a PR in
   Hobie1Kenobi/agentic-crypto-swarm-prototype, ready to run as-is.
3. Payment is released only after you have run it and accepted the PR — the
   money stays on your side until the work checks out; we don't take payment
   up front either.

Core-file fingerprints (SHA-256, recorded at build time so the delivered PR
can be matched against exactly what was demonstrated):

```text
f2b35adb449ed69de982bd09c2cd492cbfbe2b9e063065fffa1f4ab8d94e9b50  buyer.py
04f94f1b401b773127479af3aa57ef8081ca963404e8fb39538c29d5b7b377bb  test_buyer.py
638b2b4ea8488354eef406a82f4b8555cf5235e74b2b5d1221c2c610d5472351  catalog.json
3b3b389b46a31bd19209d4016ecb49ee3b8e757dc0b00b7b341acfea2fd1a013  requirements.txt
```
