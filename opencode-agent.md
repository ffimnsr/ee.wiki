# OpenCode agent (Go and Zen)

`ee-agent-opencode` is one ACP agent server that can talk to either OpenCode
service surface, Zen or Go. Surfaces, models, and protocol dialects are three
separate decisions, so the agent requires an explicit surface and an exact model
id before it builds any request.

OpenCode owns accounts, billing, balances, usage limits, and model availability.
EE only holds the API key you give it and presents that key to the surface you
selected.

## Configure

```toml
[agents]
enabled = true
default_agent = "opencode"

[agents.servers.opencode]
label = "OpenCode Zen"
command = "ee-agent-opencode"

[agents.servers.opencode.env]
OPENCODE_SURFACE = "zen"
OPENCODE_MODEL = "gpt-5.5"
```

`OPENCODE_API_KEY` must come from the process environment or the encrypted
secret store; never store a real key in a checked-in TOML file. `ee do config
setup agent` discovers the binary as a local `ee-*-agent` server in
`~/.local/bin` and prompts from its `--ee-config` manifest.

Run a second server id with a different surface or model when you want both
surfaces available; each id keeps its own process and session state.

### Optional second opinion

Route the one Rubber Duck to a contrasting model on the same surface:

```toml
[agents.rubber_duck]
enabled = true
target = "model:kimi-k3" # or auto
# timeout_ms = 90000
```

The critic must be another documented model on the same surface, from a
different declared vendor (the critic is contrast, so EE will not pair two
models from the same vendor). `auto` picks the first advertised model from a
different vendor family; `model:<id>` pins one documented id. The client runs
the review itself in an isolated read-only ACP session and applies the selected
model with `session/set_config_option`; this agent carries no critic code or
critic environment variable. Legacy provider critic variables such as
`OPENCODE_CRITIC_MODEL` and `OPENCODE_RUBBER_DUCK_MODE` are ignored.
`/rubber-duck` then runs one unconstrained read-only critique: the critic can
make as many read-only tool calls as needed, reports full findings, and the
root model synthesizes them. Live progress and tool activity appear in the EE
status bar while the review runs.

An unusable critic never stops the agent: EE starts root-only and
`/rubber-duck status` reports the unavailable route.

## Surfaces

| Surface | Root | Typical use |
|---|---|---|
| Zen | `https://opencode.ai/zen/v1` | Pay-as-you-go access to many vendors' models |
| Go | `https://opencode.ai/zen/go/v1` | Subscription plans that include a model selection |

`OPENCODE_SURFACE` accepts exactly `zen` or `go`. There is no default: an
unset or misspelled value stops the agent before any request exists, so a
billable model is never chosen for you.

## Endpoint and dialect map

One model id can exist on both surfaces while reaching a different endpoint and
speaking a different protocol, so the agent routes by the exact
`(surface, model)` pair, never by model-name prefix and never by one dialect
followed by another.

| Surface | Dialect | Representative model ids | Endpoint |
|---|---|---|---|
| `zen` | OpenAI Responses | `gpt-5.5`, `gpt-5.6-luna`, `grok-4.5`, `muse-spark-1.2` | `https://opencode.ai/zen/v1/responses` |
| `zen` | Anthropic Messages | `claude-opus-4-5`, `claude-sonnet-4-5`, `qwen3.7-max` | `https://opencode.ai/zen/v1/messages` |
| `zen` | OpenAI-compatible Chat Completions | `deepseek-v4.1-flash`, `glm-5.3`, `kimi-k3`, `minimax-m3` | `https://opencode.ai/zen/v1/chat/completions` |
| `go` | OpenAI Responses | `grok-4.7`, `gpt-5.6-luna`, `muse-spark-1.2-contributor` | `https://opencode.ai/zen/go/v1/responses` |
| `go` | Anthropic Messages | `minimax-m3`, `qwen3.8-max`, `qwen3.7-plus` | `https://opencode.ai/zen/go/v1/messages` |
| `go` | OpenAI-compatible Chat Completions | `glm-5.3`, `kimi-k3`, `longcat-2.0`, `deepseek-v4-pro` | `https://opencode.ai/zen/go/v1/chat/completions` |

Run `ee-agent-opencode --print-catalog` for every routable pair with its dialect
and endpoint, or `ee-agent-opencode --print-route` with `OPENCODE_SURFACE` and
`OPENCODE_MODEL` set to check one pair.

## Reasoning effort

`OPENCODE_REASONING_EFFORT` accepts `low`, `medium`, or `high` (case-insensitive)
and is sent only through the field the routed dialect documents:

| Dialect | Request field |
|---|---|
| OpenAI Responses | `reasoning.effort` |
| OpenAI-compatible Chat Completions | `reasoning_effort` |
| Anthropic Messages | none — EE sends nothing and prints one stderr warning |

The Messages dialect takes a token budget rather than an effort level, and EE
will not send an unverified field or invent a budget mapping, so those routes
keep their request shape and say so at startup. Leaving the variable unset (or
empty) sends the dialect default. An unsupported value is rejected at startup,
before any request exists.

## Model ids

Pass model ids exactly as OpenCode documents them. The agent rejects, with
guidance and before any request:

- unknown ids on the selected surface, and ids that belong to the other
  surface,
- retired ids that upstream deprecated,
- OpenCode TUI aliases such as `opencode/gpt-5.5` or `opencode-go/kimi-k3`;
  pass the bare id instead,
- models served by a protocol class EE does not implement (see below).

## Unsupported models

Models that OpenCode serves through the Google Generative Language protocol are
not supported yet. Selecting one fails closed with an explicit unsupported-model
message and no request is sent. Adding that protocol requires its own codec and
security review; it is never reached by falling back to another dialect.

## Credential and trust boundary

- `OPENCODE_API_KEY` is read from the environment or `.env`, never from a
  command-line flag, and is sent only as `Authorization: Bearer` to the fixed
  endpoint of the selected route.
- Endpoints come from the catalog constants above. There is no
  `OPENCODE_API_URL`-style override, so a rejected model or a modified
  environment cannot disclose the key to another origin.
- The key never appears in the setup manifest, transcripts, checkpoints,
  session state, diagnostics, or error text. Error details name the surface,
  model, and dialect instead.
- Setup may store the key in EE's encrypted secret store; EE does not send it
  anywhere except the selected surface.
- A same-surface critic runs through this agent's own ACP session: it uses the
  same key, the same trust rules, and the same catalog endpoints. Model metadata
  discovery never selects it.

## Model metadata discovery

`ee-agent-opencode --discover-models` performs one explicit, bounded request to
`<surface root>/models` and prints the advertised ids next to their static
routing status:

```json
{
  "surface": "zen",
  "routing": "static-catalog-only",
  "models": [{ "id": "gpt-5.5", "routed": true }]
}
```

The report is display-only. Fetched metadata cannot select an endpoint or
dialect, cannot add a route, and cannot change how an unknown id is handled;
`routed` mirrors the static catalog exactly. Only ids are kept — other provider
payload fields, and the credential, are never printed.

## Keeping the catalog current

Routing is static data in `crates/ee-agent-opencode/src/routes.rs`, one entry per
documented model, with fixtures under `crates/ee-agent-opencode/tests/`. When
OpenCode changes availability:

1. update the affected catalog rows from the upstream documentation,
2. move removed ids to the retired list with the upstream deprecation date,
3. refresh the request/response fixtures for the affected dialect,
4. run `cargo test --quiet -p ee-agent-opencode`.

Do not add model-name heuristics, prefix matching, or live-metadata-driven
routing: a model that is not in the table is rejected on purpose.

## Privacy and retention

OpenCode's own documentation governs what Zen and Go do with prompts, outputs,
and account data:

- <https://opencode.ai/docs/zen/>
- <https://opencode.ai/docs/go/>

That policy is upstream-owned. EE does not change it, cannot vouch for it, and
does not add its own telemetry to these requests.
