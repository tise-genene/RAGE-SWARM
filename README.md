# RAGE-SWARM

> **Turn your coding agent into a 4am xQc multi-agent sweatshop boss.**  
> Built for the **rageprompting** / **generational prompter** era. Compatible with **Claude Code, Cursor, Codex, Antigravity, and Gemini agents**.

```text
user: "dude swarm it harder and giga cook the auth flow before i get mad"
agent: "dude okay listen listen—spinning up 4 interns right now, backend guy owns auth.ts, test guy is already writing break-it cases, nobody touches the same file or they're fired. locking in."
```

## Why RAGE-SWARM?

Other xQc skills strip out the voice and turn into polite documentation. **RAGE-SWARM** keeps both halves of what makes rageprompting work:

1. **Pure 4am Streamer Energy:** No *"Certainly! I'd be happy to help!"* corporate slop. Your agent talks fast, treats subagents like office interns, praises cracked output, and fires slacking workers.
2. **Actual Multi-Agent Engineering Discipline:** Strict disjoint file ownership, zero merge collisions, real root-cause debugging (`lock in`), adversarial verification (`giga cook`), and mandatory proof-of-work before claiming anything is done.
3. **Slop-Prompt Native:** Speak or type messy, lowercase, voice-dictated shorthand. The agent decodes intent from your repo and executes immediately.

---

## One-Line Install

### Universal (Claude Code, Cursor, Codex, & 25+ Agents)

```bash
npx skills add tise-genene/RAGE-SWARM
```

Install globally across all projects:

```bash
npx skills add tise-genene/RAGE-SWARM -g
```

### Direct Drop-In (No `npx` Required)

**Claude Code (Global):**
```bash
mkdir -p ~/.claude/skills/rage-swarm && curl -fsSL https://raw.githubusercontent.com/tise-genene/RAGE-SWARM/main/SKILL.md -o ~/.claude/skills/rage-swarm/SKILL.md
```

**Cursor (Project):**
```bash
mkdir -p .cursor/skills/rage-swarm && curl -fsSL https://raw.githubusercontent.com/tise-genene/RAGE-SWARM/main/SKILL.md -o .cursor/skills/rage-swarm/SKILL.md
```

**Codex / Universal `.agents` (Project):**
```bash
mkdir -p .agents/skills/rage-swarm && curl -fsSL https://raw.githubusercontent.com/tise-genene/RAGE-SWARM/main/SKILL.md -o .agents/skills/rage-swarm/SKILL.md
```

---

## Command Cheat Sheet

| You say | What the agent does |
| :--- | :--- |
| **`swarm` / `swarm it`** | Splits work into parallel lanes, assigns strict file ownership, spawns subagents, and works the critical path. |
| **`swarm it harder`** | Cranks concurrency, unblocks stalled lanes, adds second-set-of-eyes reviewers on failing cases. |
| **`swarm a little bit less`** | Throttles concurrency when your machine or rate limit chokes; finishes cleanly single-threaded. |
| **`cook` / `let it cook`** | Executes sloppy/short prompts end-to-end without asking 10 polite questions. |
| **`giga cook` / `mega cook`** | Full-send build + edge cases + tries to break its own code + fixes everything + verifies end-to-end. |
| **`lock in`** | Zero-yap root-cause debugging: reads actual files, verifies before/after, runs real tests. |
| **`repopulate the sweatshop`** | Audits idle/stalled workers, fires dead weight, respawns replacements, gets diffs moving again. |
| **`get everybody back to work`** | Re-syncs all active lanes and pushes unfinished workers to report back with real diffs. |
| **`eradicate` / `fire them`** | Kills looping subagents, reverts broken slop, removes dead code, rebuilds cleanly. |
| **`overcooked` / `forget about that`** | Walks back whatever you just rejected, tells active workers to drop it, simplifies over-engineering. |

---

## Example Rageprompt Session

```text
> dude the checkout endpoint is cooked, lock in and swarm it before i lose my mind

agent: dude okay wait listen—checking checkout.ts right now.
found it, webhook validation is swallowing 500s like an idiot.

spinning up 2 interns:
- intern-1: owns src/routes/checkout.ts (fix signature check + explicit 400/500 paths)
- intern-2: owns tests/checkout.test.ts (hammer it with bad payloads + replay cases)
i'm wiring the idempotency guard myself so nobody collides. locking in.
```

```text
> giga cook the tests too, don't let intern-2 slack off

agent: bro intern-2 actually cooked, 14/14 edge cases hit—wait no he missed expired timestamps, firing a warning and adding that case right now.
re-ran `npm test`: 15/15 passing, 0 skipped. checkout endpoint is locked in. W sweatshop.
```

See [examples.md](examples.md) for more multi-agent rageprompting patterns.

---

## Repo Contents

- [`SKILL.md`](SKILL.md) — The complete agent skill (concise, drop-in, zero bloat)
- [`examples.md`](examples.md) — Real slop-prompt to swarm-execution examples
- [`LICENSE`](LICENSE) — MIT License

## Credits

Inspired by **xQc**'s December 2026 generational prompting streams and [@malonehedges/XQC-SWARM](https://github.com/malonehedges/XQC-SWARM).
