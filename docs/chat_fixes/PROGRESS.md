# Chat open speed and memory: progress

Where the work stands, measured numbers, and what changed from the plan. Newest first inside each section. Read this
first when picking the work up.

| Phase | State |
|---|---|
| 0 · Measure + probes | not started |
| 1 · Shared screen code | not started |
| 2 · Per-update costs | not started |
| 3 · Windowed backends | not started |
| 4 · Previews + details | not started |
| 5 · Cold-start cache (optional) | not decided |

## Decisions (see 00-README.md § Decisions)

| # | Decision | Answer | Date |
|---|---|---|---|
| D1 | where conversion runs | — | — |
| D2 | probe the Antigravity hub on the phone | — | — |
| D3 | existing bugs: fold in or separate | — | — |
| D4 | "go to first message" | — | — |
| D5 | sizes | — | — |

## Test chats (Phase 0.3)

| Agent | Chat id | Messages | History bytes | Notes |
|---|---|---|---|---|
| OpenCode | | | | |
| Claude Code | | | | |
| Codex | | | | |
| DeepSeek Harness | | | | |
| Antigravity | | | | |
| On-device | | | | |

## Measurements

### Open time (tap → first frame with rows, ms)

| Agent | Before (Phase 0) | After 1 | After 2 | After 3 | After 4 | Re-open after 3 |
|---|---|---|---|---|---|---|
| OpenCode | | | | | | |
| Claude Code | | | | | | |
| Codex | | | | | | |
| DeepSeek Harness | | | | | | |
| Antigravity | | | | | | |
| On-device | | | | | | |

Per stage (Phase 0): fetch / decode / convert / rows / first frame — fill per agent below.

### Memory (Java heap, MB)

| Agent | Empty app | After open | After 2 scroll passes | Soak start → end (30 min) | Top retainers |
|---|---|---|---|---|---|
| OpenCode | | | | | |
| Claude Code | | | | | |
| Codex | | | | | |
| DeepSeek Harness | | | | | |
| Antigravity | | | | | |
| On-device | | | | | |

### Probes (Phase 0.4)

| # | Result |
|---|---|
| P1 Antigravity page bounds | |
| P2 Antigravity disable_rehydration | |
| P3 Codex itemsView | |
| P4 OpenCode small page + single message | |
| P5 dsh log framing | |
| P6 Claude buffer gap (bug B1) | |
| P7 gzip | |

### Other numbers

| What | Value |
|---|---|
| Parser benchmark, old vs new (Phase 1.1) | |
| `dexdump` `ins` of ChatScreen content lambda (Phase 1.9) | |

## Steps

### Phase 0
- [ ] 0.1 `CHAT_PERF` timing logs
- [ ] 0.2 memory baseline + soak + heap dump
- [ ] 0.3 test chats recorded
- [ ] 0.4 probes P1–P7

### Phase 1
- [ ] 1.1 parser (+ parity test)
- [ ] 1.2 dividers
- [ ] 1.3 row window
- [ ] 1.4 top row, divider rule, anchor
- [ ] 1.5 no skeleton gate
- [ ] 1.6 scroll memory by key
- [ ] 1.7 parsed-row budget, prewarm
- [ ] 1.8 prompt navigator / jump buttons
- [ ] 1.9 capture count checked

### Phase 2
- [ ] 2.1 Claude Code
- [ ] 2.2 Codex
- [ ] 2.3 OpenCode
- [ ] 2.4 DeepSeek Harness
- [ ] 2.5 Antigravity
- [ ] 2.6 On-device
- [ ] 2.7 screen side (StepGroups off main, identity-miss log)

### Phase 3
- [ ] 3.0 contract
- [ ] 3.9 consumers (before the first real window)
- [ ] 3.1 OpenCode
- [ ] 3.2 Codex
- [ ] 3.3 DeepSeek Harness (bridge index + app)
- [ ] 3.4 Claude Code (bridge paging + app)
- [ ] 3.5 Antigravity (plan A / B / C after P1–P2)
- [ ] 3.6 On-device (nothing unless Phase 0 says so)
- [ ] 3.7 kept tails
- [ ] 3.8 trim

### Phase 4
- [ ] 4.0 shared (preview format, `fullSize`, card, details cache)
- [ ] 4.1 Claude Code
- [ ] 4.2 Codex
- [ ] 4.3 OpenCode
- [ ] 4.4 DeepSeek Harness
- [ ] 4.5 Antigravity

### Phase 5 (optional)
- [ ] decided
- [ ] disk tails

## Changes to the plan

(none yet)
