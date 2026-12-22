# claude-kit — Roadmap

The board is the only list of what is open. Decisions and their reasons stay in `CLAUDE.md`.

## Board

Updated 2026-12-22. `[ ]` open · `[~]` in progress · `[x]` done (with the date) · `[-]` dropped (with the reason).
P1 = wrong results, lost data, or it blocks the next release · P2 = do next · P3 = nice to have.
An ID never changes and is never reused; use it in commit messages.

### Now (in progress or first in line, at most 3)

- [ ] **KIT-01** · P1 · **The home PC still runs joao-kit 0.1.0** (installed 2026-11-04; this repo is at 0.3.1). There the
  router, the branch guard, the context bridge, the three model-pinned agents and `pick-model` do not exist, and
  `~/.claude/CLAUDE.md` predates the "Models and effort" and "Finish on main" rules. Do: `/plugin update
  joao-kit@claude-kit` in a terminal session, restart, then copy `global/CLAUDE.md` over, keeping that machine's
  graphify section. Decide first whether its settings (Opus at high effort) should become the kit's default (Sonnet
  at medium).
- [ ] **KIT-02** · P2 · **The identity guard misses three forms of the command** (`hooks/identity_guard.py:28` and `:105`).
  Reproduced 2026-12-21 in a repo with commits it should block: `git push` is blocked, but `git commit -m x && git push`,
  `git -c user.email=<work address> commit` and `git --no-pager push` all pass. Done when: every commit and push in a
  command is checked, options before the verb are understood, and each form has a test.

### Next

- [ ] **KIT-04** · P2 · Watch a few sessions after KIT-01: are the router's hints right (false positives go into the corpus),
  and are the agents' reports good enough to save tokens overall?
- [ ] **KIT-05** · P2 · Token savings bigger than routing, measured as share of the usage limit: a cold-cache hint (idle past
  the cache TTL is when `/clear`, `/compact` or a model switch costs nothing extra), a context-size hint, a pinned model
  for `work-reviewer`, cost per call in the status line, fewer MCP connectors per project.
- [ ] **KIT-09** · P3 · Test `opus-thinker` at medium against high on five past hard questions; keep high only if it finds more.
- [ ] **KIT-06** · P3 · "Model hints" lines in the CLAUDE.md of prosumer and Loom.
- [ ] **KIT-07** · P3 · Decide whether to lint: `ruff check .` with its default rules reports 34 findings, all in
  style rules; there is no ruff config here and the CI does not run it.

### Later

- [ ] **KIT-08** · P3 · Write up the router measurement (652 labelled prompts, an honest blind set): the most shareable thing
  here, per the 2026-11-16 product review.

### Done since the board started

- [x] 2026-12-22 — **KIT-03**: the router, the skill, the settings and the global file know the 5.6 models and follow the Opus 5.6
  guide (`CLAUDE.md`, decision of 2026-12-22). joao-kit 0.3.1; new test for which versions keep the cache.
- [x] 2026-12-21 — Review: 135 tests pass. `templates/ROADMAP.md` added, and the `new-project` skill now starts a project
  with a board like this one.
