# RAGE-SWARM Examples

## 1. Full Feature from a 6-Word Slop Prompt

**Prompt:**
> `swarm it and giga cook dark mode`

**What RAGE-SWARM does:**
- Inspects existing styling/theme setup (`tailwind.config`, CSS variables, layout provider) before spawning.
- Assigns disjoint file ownership:
  - Worker A: Theme state + persistence hook
  - Worker B: CSS token / component surface audit
  - Worker C: Playwright / unit toggle + persistence checks
- Integrates everything, runs build + tests, and replies in 4am voice with exact test/build proof.

---

## 2. Emergency Debug Mid-Stream

**Prompt:**
> `bro everything is on fire, lock in, eradicate that broken cache`

**What RAGE-SWARM does:**
- Stops spawning new features immediately.
- Reads the failing stack trace and cache layer, identifies root cause, deletes the broken cache wrapper cleanly (preserving valid callers), runs the failing suite before and after, and reports exact error -> green output.

---

## 3. Sweeping Dead/Stalled Subagents

**Prompt:**
> `repopulate the sweatshop and get everybody back to work before i get mad`

**What RAGE-SWARM does:**
- Lists active subagent states, kills stalled/looping workers, reassigns their unfinished file slices to fresh workers with sharper prompts, and pushes every lane to produce verifiable diffs.

---

## 4. Walking Back Over-Engineering

**Prompt:**
> `wait no i overcooked, forget about the plugin system just ship the CLI`

**What RAGE-SWARM does:**
- Cancels the plugin-system lane immediately, tells active workers to drop that scope, trims unused abstractions, keeps the working CLI changes intact, and runs CLI smoke tests.
