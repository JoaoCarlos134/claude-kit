# CLAUDE.md — claude-kit

My personal base for Claude Code: a plugin marketplace with one plugin, `joao-kit` (agents, skills, hooks),
plus the global CLAUDE.md and settings every machine gets. README.md has the piece-by-piece table.

**Status (2026-12-22): active, joao-kit 0.3.1; the home PC still runs 0.1.0 (KIT-01).** **Tracker:** `ROADMAP.md`. joao-kit 0.3.0 (2026-11-13) replaces the router's keyword regexes with a scored classifier
measured on a labeled corpus (`tests/router_corpus`).

## Commands

```bash
python -m pytest tests -q        # all hooks, against real throwaway git repos and transcripts
python tests/router_corpus/router_eval.py --errors   # router accuracy per split, with every miss
# live check of the plugin from this folder, on Haiku (cents): run in a throwaway git repo
claude -p "<prompt>" --plugin-dir plugins/joao-kit --model haiku --output-format json
```

Live-checked 2026-11-11 with `--plugin-dir`: haiku-worker ran on claude-haiku-5-5 and received the bridge
context and CLAUDE.md; the router's note reached Claude on a second prompt; the Stop hook's reminder led
Claude to fast-forward a new branch into main. `/joao-kit:pick-model` got the live state line, but not at
load: on this machine Claude Code handed the `!` command to Claude to run, and the first try failed on
a bash-only `||` in PowerShell 5.1 (since removed).

Changes reach a machine only after they are pushed and the plugin is updated there
(`/plugin update joao-kit@claude-kit` in a terminal session, then restart). `global/CLAUDE.md` is copied
to `~/.claude/CLAUDE.md` by hand or by the NEW_MACHINE.md prompt.

## Rules

- Hooks: Python standard library only, `python` on PATH, must work on Windows and Linux (CI runs both).
  A hook never breaks the session: unexpected input or errors -> exit 0 and say nothing. Read stdin as
  UTF-8 bytes (Portuguese prompts break the Windows default code page); print JSON with `json.dumps`
  defaults (ASCII-escaped).
- Tests use real temporary git repos and fake transcripts, never the user's own `~/.claude`.
- Only things true for a project I haven't started yet go here (README "Rule for adding things").
- Model names, prices and cache facts must change together in: `PRICES` / `LONG_INPUT` in
  `hooks/model_state.py`, `EFFORT_KEEPS_CACHE_FROM` in `hooks/model_router.py`, `modelSettings` in `global/settings.json`, the Costs and effort sections of
  `skills/pick-model/SKILL.md`, the agent descriptions, and README's table.
- Hooks need Python 3.11+ (CI runs 3.11 and 3.12 on Linux and Windows).

## Decisions (newest first)

- **2026-12-22 — Aligned with Anthropic's guide for Opus 5.6, without pasting its prompts.** Why: the guide says its sample
  texts are for apps that call the API, and that Claude Code already builds its own. What did apply: medium is the
  starting effort (Opus 5.6 was going to inherit "high" from 5.5, and a level is not the same amount of thinking on both),
  the 5.6 models are known to the router, `sonnet-worker` finishes the part inside its brief instead of stopping, and the
  global file says when to finish without asking. `global/settings.json` also gives each current model the full 1M window:
  a model without its own entry compacts at about 400K, which cut a long session short on 2026-12-21. `opus-thinker` stays
  at high as the one exception, because it is called only for the hard step; KIT-09 tests that. Rejected: adding the
  guide's progress, research and writing texts "just in case" (each costs tokens and the guide says to add them only
  after seeing the behaviour).

- **2026-11-13 — Router 0.3.0: a scored classifier that stays silent when unsure; no model call, no
  fallback note.** Measured on 652 labeled prompts (`tests/router_corpus`); `blind2.jsonl` (100 prompts by
  an Opus agent that never saw the classifier, scored once on frozen code) is the honest number: deep
  recall 56%, chore recall 64%, false-nudge 2% (the 0.2.0 regexes on the same set: 28% / 44% / 10%).
  The targets (90% / 85%) are met only on prompts I wrote myself (tune, holdout) and on `blind.jsonl`,
  which was used to tune v2: keyword rules overfit, every new author brings new words. blind2 stays honest
  only until someone tunes on its misses (the CI test and `--errors` print them); the next honest number
  then needs a blind3 from a model that hasn't seen the classifier. Rejected, with numbers: stdlib naive
  Bayes (blind2 76% / 88% but 20% false nudges; tried without an abstain margin, which might still save
  it); a Haiku judge through a trimmed `claude -p` (about 1,200 tokens, a second plan request and
  3.5 s on every prompt, still deep 57-68%; untrimmed it is ~29,500 tokens); a ~50-token note on
  unlabeled prompts asking the session model to judge itself (Sonnet delegated 0 of 8 with or without
  it, and on the default Sonnet setup its only move is opus-thinker, which spends more tokens, not less).
  Why keep a router at all: its deep and chore labels are right 84-88% of the time (standard 79%), and a
  wrong hint is worse than none. Also supersedes the 2026-11-11 rule that questions get no label: a
  question now gets deep when it has two deep matches or 15+ words.

- **2026-11-11 — Default model Sonnet 5.5 at medium effort (was Opus at high), in `global/settings.json`
  and on this machine.** Why: the session itself keeps the full context and memory, at half Opus 5.5's
  price per token; the router plus `opus-thinker` bring Opus in only for the hard step, and `/model opus`
  at the start of a session that will be deep all through costs nothing extra. Bulky chores in a big
  Sonnet session still go to `haiku-worker` (Haiku 5.5 is about 20x cheaper). Rejected: keeping Opus as
  the default and only delegating down, because then every turn of every session pays Opus prices for
  reading the context. Revisit if Sonnet's answers on everyday work in prosumer or Loom turn out
  noticeably worse.

- **2026-11-11 — Model routing delegates to model-pinned agents instead of switching models.** Why: no
  hook output can set the model or effort (hooks docs: PreModelSwitch can only allow, ask or block a
  switch the user started), and the desktop app refuses `set_session_model` on the session itself. A
  subagent runs on its own `model` and doesn't touch the parent's prompt cache. In a long session every
  tool call re-reads the whole context (about $0.03 a call at 150k tokens on Opus 5.5), so moving
  multi-step chores out of it is where the saving is. Rejected: installing digital-stoic-org's
  `pick-model` with `npx skillfish` (third-party code; its model table predates Opus 5.5 and Sonnet 5.5;
  its `model: sonnet` frontmatter makes the skill itself a cache-breaking model switch per Claude Code's
  prompt-caching docs; its `pick-model-state` script isn't on this machine); a Haiku API call inside the
  hook (needs a key, adds latency and cost to every prompt; keyword heuristics are free and good enough
  for a hint Claude can overrule); Agent-tool forks (full context, but they always run on the parent's
  model).
- **2026-11-11 — Cheap agents keep the project's memory through a SubagentStart hook (`context_bridge.py`).**
  Why: subagents load the CLAUDE.md files but not the auto memory or anything from the session, and the
  user asked for cheaper models "while still having the memory and context of the project". The bridge
  adds the MEMORY.md index plus a digest (recent requests, files edited, git status): a couple of
  thousand tokens at the agent's price. `work-reviewer` is excluded on purpose (fresh eyes).
- **2026-11-11 — The router tells Claude on every mismatched prompt, tells the user once per hint per
  session (again after 15 prompts).** Why: delegation only happens if Claude sees the hint each time; the
  user needs it once. Standard work on Opus is flagged only at xhigh or max, and delegation is suggested
  only above 40k tokens of context, because Opus 5.5 is just 2x Sonnet 5.5 and small sessions save little.
  Questions ("what is", "why", "o que e", "explain") get no label: a 43-prompt probe by the reviewer
  showed them being sent toward Haiku or sonnet-worker when only the main session can answer them.
- **2026-11-11 — The router never guesses the model from settings files.** It uses the newer of the last
  response's model (transcript) and the model SessionStart or PostModelSwitch reported, else
  `ANTHROPIC_MODEL`, else stays silent. Why: in a live `claude -p --model haiku` run, SessionStart carried
  no `model` and UserPromptSubmit no `effort`, and the settings file said `opus`, so the router gave a
  wrong "fits" verdict. A wrong hint is worse than none; from the second prompt on, the transcript knows.
- **2026-11-11 — `pick-model` sets no `model`/`effort` frontmatter.** Why: a skill whose model differs from
  the session's turns that turn into a model switch (full uncached re-read).
- **2026-11-11 — Finish on main: a CLAUDE.md rule for my own repos, enforced by a Stop hook.** Why:
  parallel desktop sessions left work on unmerged branches and it got redone (Loom's two lines diverged
  at 7ae5dde and had to be ported back together). A branch counts as this session's only if its tip
  moved since the SessionStart snapshot AND that tip is in this worktree's own HEAD reflog since the
  session started. The first version used "tip moved + not checked out in another worktree", and the
  work-reviewer showed it blamed this session for another session's branch once that worktree was
  removed or switched branch. A repo missing from the snapshot is judged by its checked-out branch only.
  Only the first reminder per branch makes Claude continue (each continuation is a full-context call);
  later commits only notify the user. Scoped to personal repos like identity_guard, because employer
  repos merge through pull requests (`CLAUDE_KIT_BRANCH_RULE=all` overrides). Rejected: SessionEnd (it
  can't make Claude act), blocking every Stop (forces a merge after each turn), squash merges (git can't
  see the branch as merged, so the session-start report would list it forever). Known limit: two
  sessions in the same checkout (no worktrees) share one HEAD reflog, so each can be reminded about the
  other's branch.

## Where to continue

The board in `ROADMAP.md`. Start with KIT-01.
