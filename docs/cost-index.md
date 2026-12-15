# Skill pack cost index

What published skill packs cost in Claude Code's listing budget — the tokens paid
on **every session**, before you type anything.

Regenerated weekly by [`cost-index.yml`](../.github/workflows/cost-index.yml).
Every figure is a real scan of a fresh clone; each pack's commit SHA is recorded so
any row can be reproduced. Measured with skillmeter `0.1.0` against the default
budget of **2,000 tokens** (1% of a 200,000-token window).

Last regenerated: **2026-12-15**

| pack | commit | skills | listed | listing tokens | vs budget | go dark | body | resources |
|---|---|--:|--:|--:|--:|--:|--:|--:|
| [obra/superpowers](https://github.com/obra/superpowers) | `522986d` | 15 | 15 | **474** | 0.24x | 0 | 34,832 | 50,104 |
| [anthropics/skills](https://github.com/anthropics/skills) | `c82f95b` | 20 | 20 | **2,047** | 1.02x | 1 | 71,203 | 592,562 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8` | 26 | 26 | **2,148** | 1.07x | 1 | 78,686 | 54,675 |
| [managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills) | `4858273` | 204 | 200 | **25,845** | 12.92x | 175 | 468,302 | 1,346,629 |

## All of them installed together

| | |
|---|--:|
| skills found | 265 |
| entering the listing | 261 |
| **listing metadata** | **30,514 tokens** |
| budget | 2,000 tokens |
| over budget by | 28,514 tokens (15.26x) |
| keep their description | 44 |
| **go dark** | **217** |

A skill that goes dark keeps its name in the listing but loses its description, so
the agent sees a name it cannot route to.

## Reading these numbers

**"Go dark" is a best case.** Claude Code evicts least-used skills first, which
needs runtime data skillmeter does not have. The real figure is no better than the
one shown.

**The tokenizer is a proxy.** Counts use `o200k_base`, which is OpenAI's
tokenizer — Anthropic publishes no offline tokenizer for current Claude models.
Absolute numbers are close estimates; comparisons between packs are reliable,
because every pack is measured the same way.

**A large pack is not a badly-built pack.** A pack costing more than the budget is
not doing anything wrong — it is simply larger than one session's allowance, and
the cost is only paid for what you actually install. The point of this table is to
make that cost visible before you install, not to rank quality.

Reproduce any row:

```bash
git clone --depth 1 https://github.com/<owner>/<repo>
skillmeter <repo> --json
```
