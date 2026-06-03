# Stop Claude Code from getting worse in long sessions.

> I built **[Deja](https://github.com/Deja922/Deja)** — a context compression middleware that cuts prompt token usage by 71.6% in long AI coding sessions, without losing memory or quality.

| | Baseline | Deja | Δ |
|---|---|---|---|
| Token usage (20 rounds) | 213,721 | 60,628 | **-71.6%** |
| Response quality | 7.4 / 10 | 8.2 / 10 | **+0.8** |
| Memory retention | 10 / 10 | 10 / 10 | **✓** |

> Real Claude Sonnet API, 20-round coding session, no mocking.

---

**[→ See Deja on GitHub](https://github.com/Deja922/Deja)**
