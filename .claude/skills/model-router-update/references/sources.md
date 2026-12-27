# Where upstream changes appear

Primary sources settle facts. Search results and X only point at them.

| Upstream | Release feed | Model facts | Local check |
|---|---|---|---|
| Codex | `gh release view rust-v<version> -R openai/codex`; [changelog](https://learn.chatgpt.com/docs/changelog) | [Codex models](https://learn.chatgpt.com/docs/models); `developers.openai.com/api/docs/models/<id>` | `codex debug models`, `codex exec --help` |
| Claude Code | `raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md` | The `claude-api` skill; [models overview](https://platform.claude.com/docs/en/about-claude/models/overview) | T3's `claudeAgent.json` catalog, `claude --help` |
| Grok | `https://x.ai/cli/changelogs/<version>.external.md` per version, which fetches with `curl`; [changelog page](https://x.ai/changelog/build) (403 to fetchers); `~/.grok/CHANGELOG.md` (last few versions only) | `docs.x.ai` model pages | `grok models`, `grok --help` |
| Antigravity | `agy changelog` (no public feed; self-updates) | [Gemini models](https://ai.google.dev/gemini-api/docs/models), [pricing](https://ai.google.dev/gemini-api/docs/pricing) | `agy models`, `agy --help` |
| T3 Code | `gh release view v<version> -R pingdotgg/t3code` (stable only; ignore nightlies) | `orchestrator_capabilities`, `~/.t3/caches/*.json` | `t3 --version`, desktop app version, source at the tag |

OpenAI's blog and `x.ai` pages return 403 to plain fetches. For OpenAI, use the API model page and a reporting source that quotes it.

## What counts as relevant

- **Models:** additions, retirements and their dates, ladder and default changes, prices, context limits, plan availability.
- **CLI:** any flag, default, exit code, JSON field, or sandbox behaviour in a registry row or qualifier. Check changes to headless runs, permission rules, and subagent effort in particular.
- **Skip:** TUI polish, IDE fixes, and cloud or gateway fixes that the registry never mentions.

## T3 Code compatibility

The server and desktop client ship together, so compare `t3 --version` with the desktop version and report a mismatch. For a new stable release:

1. Read the release notes for delegated tasks, MCP tools, runtime modes, schedules, and provider adapters.
2. Diff the source files the registry cites, between the reviewed tag and the new one. Start with `apps/server/src/mcp/OrchestratorMcpService.ts`, `apps/server/src/orchestration-v2/Adapters/CodexAdapter.ts` (`CodexAdapterV2.ts` before v0.1.17), and `apps/server/src/provider/CodexManagedRuntime.ts`. Use a blobless clone and fetch files by path, because `git grep` over one downloads every blob.
3. Re-check `orchestrator_capabilities` against the route table, including each route's option names and values.
4. Re-test any "Not exposed" or "not applied" line the release may have fixed with one small delegated task, and verify from provider logs, not from T3.
5. Re-check the account rule. Run `python3 tests/test_t3_account_usage.py`, then the model-router skill's `references/t3-account-usage.py --json` against the new server: every enabled Codex and Claude account should show usage windows, with no format warning. Run it again with `--probe=all`: every account's source should read `codex-probe` or `claude-probe`; a failed probe after a Codex or Claude Code release means the request in the registry's "Usage probes" line changed. The script reads T3 internals with no stability promise (`userdata/settings.json` `providerInstances`, `userdata/server-runtime.json` `serverVersion`, and `caches/<instanceId>.json` `usageLimits` and `auth.label`), so diff `apps/server/src/provider/providerStatusCache.ts`, `packages/contracts/src/providerUsageLimits.ts`, and the plan labels in `CodexProvider.ts` and `ClaudeProvider.ts`. Compare the `delegate_task`, `orchestrator_capabilities`, and `task_cancel` tools with the list under "Version check" in `t3-code.md`. When all of it holds, raise `VERIFIED_T3_VERSION` in the script; otherwise fix the script and that list in the same PR.

## X sweep handles

Pin these with `from:`, then add a critics pass and a low-engagement practitioner pass, because viral posts alone skew positive. Read each practitioner's timeline in the window without a model keyword (`x-research.md`, checklist item 9).

- **Practitioners:** theo (Theo), davis7 (Ben Davis), simonw, mitsuhiko, swyx, steipete, kentcdodds, levelsio, mattpocockuk.
- **Benchmarks:** ArtificialAnlys.
- **Vendors:** OpenAIDevs, embirico, thsottiaux; AnthropicAI, ClaudeDevs; xai; GoogleDeepMind, antigravity.
- **T3:** theo, jullerino (Julius).

Add a handle when it keeps producing first-hand reports, and drop one that stops. Check a handle that returns nothing before dropping it: `t3dotgg` and `juliusmarminge` returned no posts on 2026-12-02 because the accounts post as `theo` and `jullerino`.
