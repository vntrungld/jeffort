# jeffort

A Claude Code mod that asks [Jev](https://typesafe.ai) (TypeSafe) how much effort each prompt needs, then sends every request of that turn at that effort. The main loop's model is never changed. Off by default; turn it on with `/jev on`.

This is a fork of [jjjjjjjjjjjjjjjjacob/jev-router](https://github.com/jjjjjjjjjjjjjjjjacob/jev-router) (MIT), taken from commit `50d7e40` on 2026-09-27. The questions sent to Jev (`hooks/lib/questions.ts`), the level policy (`hooks/lib/policy.ts`) and the eval set are kept from upstream. The parts that apply effort and filter data were rewritten.

## How it differs from upstream

| | upstream jev-router | jeffort |
| --- | --- | --- |
| How effort is applied | Tells Claude to load a `jev-<level>` skill and blocks tool calls until it does | A `turn.step` mod writes `effort` into each request of the turn |
| Turns that call no tools | May run at the session level (skill skipped) | Still routed |
| Turns from notifications, peers, plugins | Routed like ordinary prompts | Skipped; only prompts you type are routed |
| Data sent to TypeSafe | Prompt (pasted blocks removed), head/tail truncated | Same as upstream, plus masking of code blocks, secrets, URLs, e-mails, IPs and absolute paths |
| Highest effort | `max` | `xhigh` (configurable) |
| Cache | Trusts the docs | Asks before an effort change that would re-write the cache, showing how many tokens; watches real `cache_read`/`cache_creation`, warns and then pauses when an unexpected miss shows up |
| Subagents | Inherit the turn's effort; model routed by judgment/delegated | Keep their own effort; model routed as upstream, via `agent.spawn` |
| Runtime | Bun/Node, shell scripts, tool-call hooks | Runs inside Claude Code's engine; no Bun/Node needed |

## Install

Requires Claude Code **2.1.289** or later (the tested version) and a TypeSafe API key.

```bash
# 1. Add the vntrungld marketplace and install (no clone needed):
claude plugin marketplace add vntrungld/jeffort
claude plugin install jeffort@vntrungld

# 2. Key: store it in the keychain via /plugin configure (step 3), or set the env var
export TYPESAFE_API_KEY=...
```

The `vntrungld` marketplace lists both jeffort and [tightlip](https://github.com/vntrungld/tightlip). This repo and the tightlip repo carry the same catalog, so adding either one (`vntrungld/jeffort` or `vntrungld/tightlip`) gives you both plugins under `@vntrungld`; adding the other later just replaces it with the same list. Update with `claude plugin marketplace update vntrungld` and `claude plugin update jeffort@vntrungld`.

To work on the code, clone it and load it for one session instead: `claude --plugin-dir <path-to-clone>`.

3. In Claude Code: `/plugin configure jeffort@vntrungld` to enter the key and adjust options. The non-sensitive options are also in `/config`.

If your organization sets `allowManagedModsOnly` or `allowManagedHooksOnly` in managed settings, the mod will not load. If your Claude Code is older and reports that function hooks are disabled, set `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`.

## Usage

```
/jev on       turn on for this session
/jev status   show state and the last 8 decisions
/jev off      turn off
```

Each routed turn shows a dim line such as `jev → high · verification decides success (conf 0.72)`. The status line shows `jev · <level>` while routing is on. The next turn goes back to the session level unless Jev picks another level.

### Effort changes that cost the cache

Changing effort keeps the prompt cache only on Fable 5.1 and later, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5, with an API key or a Claude subscription. On any other model (Opus 5, the 4.x models), the next request re-writes the whole conversation. Before such a change, jeffort asks once for the turn:

```
jev wants medium → high for this turn (verification). On claude-opus-5 an effort change
re-writes the prompt cache: ~50k cached tokens are written again, and again when a later
turn goes back to medium. Switch?
  Switch · Keep · Always switch · Never switch
```

The token count is what the previous request left cached. It only asks while that cache is warm (the last request on the same model, under 4 minutes ago). A cold cache has nothing to lose, so the switch goes ahead without asking. *Always switch* and *Never switch* hold until `/jev on` or `/clear`. A dismissed dialog, or a `-p` run with no one to ask, keeps the session's effort. The cache guard does not count misses you agreed to.

Bedrock, Google Cloud's Agent Platform and gateways can lose the cache even on the models above. jeffort cannot tell from the model name, so it does not ask there. The cache guard catches it instead.

When a subagent's model is routed, the `jev → subagent on …` line also says how many tokens the last subagent of the same type cached on its previous model, since those are not reused. It never asks: a subagent is a new conversation, and the main session's cache is untouched.
## Options

| Option | Default | Meaning |
| --- | --- | --- |
| `typesafe_api_key` | (empty) | The key. When empty, reads `TYPESAFE_API_KEY` or `JEV_API_KEY` |
| `enabled_by_default` | `false` | Start every session with routing on |
| `max_effort` | `xhigh` | Highest level the router may pick |
| `route_subagents` | `true` | Route subagent models |
| `judgment_model` / `delegated_model` | `opus` / `sonnet` | Model for review/debug/design subagents, and for subagents doing delegated work |
| `redact` | `true` | Mask data before sending (see below) |
| `confirm_cache_loss` | `true` | On other models, ask before changing effort and show the cached tokens it costs (see below) |
| `cache_safe_only` | `true` | When `confirm_cache_loss` is off: only change effort on Fable 5.1 and later, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5 (off: change it everywhere without asking) |
| `cache_guard` | `true` | Warn on the first cache miss, pause on the second |
| `timeout_ms` | `2500` | How long to wait for Jev before the turn runs at the session level |
| `show_decisions` | `true` | Show the `jev → …` line |
| `base_url` | `https://api.typesafe.ai` | https only, or http to localhost |
| `jev_model` | `jev-1.13.0` | Pinned because the policy thresholds were tuned on this version |

## What gets sent

Only while routing is on, and only for prompts you type (no slash commands, notifications, or messages from other sessions). Each turn makes **one** request to `api.typesafe.ai/v1/systemone`, containing:

- the current prompt after filtering, at most the first 3,000 and last 1,000 characters;
- the first 1,500 characters of the previous prompt (filtered), so Jev recognizes "ok, go ahead";
- for subagents: the Agent call's `prompt` and `description`, also filtered.

The filter replaces:

| Content | With |
| --- | --- |
| pasted block | `[pasted text: N chars]` |
| fenced ``` code block | `[code block: N lines]` |
| inline code of 40+ characters | `[code]` |
| PEM keys, `sk-…`, `ghp_…`, `xox…`, `AKIA…`, JWTs, `password=…`, long hex or base64 | `<secret>` |
| URLs, DSNs (`postgres://…`) | `<url>` |
| e-mail | `<email>` |
| IPv4 | `<ip>` |
| absolute paths, `~/…`, `C:\…` | `<path>` |

Kept: short function names in backticks (`getUser`) and relative paths (`app/Http/Kernel.php`), since they tell Jev what kind of work is being asked for. The filter is regex-based, not DLP: unusual secret formats or lowercase customer names can slip through. For company repositories, check your internal policy before turning it on.

Locally, decisions are kept in the mod's `$.store` (at most 200 entries, each the first 80 characters of the filtered prompt) for tuning thresholds later.

## Test results

- `bun test ./test`: 100 unit tests for the policy (ported from upstream), the filter, the Jev client and the cache guard.
- `claude plugin test .`: 27 tests running the mod on Claude Code's real engine (per-turn routing, subagents, notifications, timeouts, base URL, filtering, cache guard, cache-loss confirmation, `/jev`). Three key behaviours were deliberately broken (skipping subagent steps, filtering, routing only cache-safe models) to confirm the tests catch each one.
- `claude plugin validate .` and `tsc` are clean.
- **Real run in a headless Claude Code 2.1.289 session** (Sonnet 5.5), against a mock Jev server on localhost:
  - The transcript records `effort: high` / `low` correctly for each routed turn, so the effort really reaches the API.
  - In the test environment (a cloud container, requests going through an `ANTHROPIC_BASE_URL` proxy), each effort change kept the cache for the system prompt and tools (~13k tokens) but **rewrote the conversation part** (~4.5k tokens). Claude Code's built-in `/effort` command costs exactly the same, so this cost comes from the environment, not the mod. The cache guard caught it and paused routing after the second time.

**Not yet verified:**
1. TypeSafe has not been called for real (no key), so the 97% accuracy is upstream's number, measured on unfiltered English prompts. The filter changes none of upstream's 42 fixtures, since they contain no code or sensitive data; your real prompts will differ. Run `TYPESAFE_API_KEY=… bun eval/run.ts` and `--no-redact` to compare, then add your own real prompts to `eval/fixtures.local.jsonl`.
2. Not tested on a machine with a subscription calling the API directly. Per the docs, effort changes keep the cache there; check the `Prompt cache (main)` line in `/usage`, or let the cache guard check for you.
3. Subagent routing has not been tested in a real session, only through the engine test suite.

## Development

```bash
bun install
bun test ./test            # unit tests
claude plugin test .       # mod tests on the engine
claude plugin validate .
tsc -p tsconfig.bun.json && tsc -p .   # tsc -p . needs .claude-plugin/types, generated by the engine when loaded with --plugin-dir
TYPESAFE_API_KEY=… bun eval/run.ts     # live eval; --no-redact; --replay
```

`hooks/lib/questions.ts` is kept word for word, because Jev reads the questions literally. Changing the wording means rerunning the live eval.

## License

MIT. See `LICENSE`: original copyright by jjjjjjjjjjjjjjjjacob, modifications by this fork.
