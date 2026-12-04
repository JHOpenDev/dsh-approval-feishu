# dsh-approval-feishu

[中文](README.md) | **English**

> Move [DeepSeek Harness](https://www.deepseek.com/en/harness/) (DSH) **permission approvals** into Feishu: whenever DeepSeek wants to run something that needs approval (e.g. a sandbox-escalated command), the plugin turns the request into an interactive Feishu card. Tap 「✅ Allow once」 or 「❌ Reject」 in Feishu and DSH immediately continues or stops.

```text
DSH session                   This plugin                       Feishu
────────                      ──────────────                    ────
Tool needs approval
  └─ approval/request ──────▶ send interactive card ───────────▶ 🔐 approval card
  (answerer waiting)          resident listener card.action.trigger ◀── you tap "Allow once"
  ◀── allowed-once ────────── card rewritten to "✅ Allowed"      card turns green
Tool continues
```

## How it works

- DSH's approval seam is the `approval/request` **waterfall event** of `@deepseek-ai/dsh-user-approval` (the host also forwards the event to connected web panels). This plugin **prepends its own answerer to the front of the listener chain**, then **races two channels**: the Feishu card and the downstream local answerer it invokes (an open DSH panel) wait simultaneously — **first decision wins**, the other side folds away automatically (the local panel gets a cancel signal, the Feishu card is rewritten to its result state). If the card can't be sent at all, the request is delegated straight to local — nothing is dropped.
- Button taps come back over the Feishu open platform's **WebSocket long connection** (`lark-cli event consume card.action.trigger`) — no public callback URL, no server to configure.
- Once decided, the plugin rewrites the original card via `im messages patch` into its result state (green "allowed" / red "rejected" / gray "timeout/cancelled/stale") and removes the buttons to prevent stray taps.
- Every approval leaves an `approval/asked` + `approval/decided` audit pair in the session log (guaranteed by DSH itself); the Feishu card is just the decision entry point.

## Installation

Prerequisites: DSH `^0.2.1-rc.3`, Node `^22.19 || >=24`, pnpm, and a **bot-identity lark-cli configuration** (the same one used by the dsh-superagent Feishu Source works).

### Option A: install from a plugin marketplace (recommended)

1. Open DSH **Settings → Plugins → Discover** and add the index URL:

   ```text
   https://raw.githubusercontent.com/JHOpenDev/dsh-approval-feishu/master/index.json
   ```

2. Search for 「飞书审批」 (or `dsh-approval-feishu`) → **Install**. Installation goes through npm (`dsh-approval-feishu@<version>`) and DSH's plugin-manager writes it into the profile.
3. Enable and configure `receiveId` in the profile's `cordis.patch.yml` (see below), then restart DSH.

### Option B: install from source

```bash
cd dsh-approval-feishu
pnpm install && pnpm check   # typecheck + 23 tests + build lib/
```

Then declare the bundle and dependency in the profile's `package.json`:

1. In the profile's `package.json`:

   ```jsonc
   // ~/.dsh/profiles/desktop/package.json
   "dsh": { "profile": { "bundles": [ /* …existing bundles…, */ "dsh-approval-feishu" ] } },
   "dependencies": {
     /* …existing dependencies…, */
     "dsh-approval-feishu": "file:/path/to/dsh-approval-feishu"
   }
   ```
2. `pnpm install`.
3. Enable and configure in the profile's `cordis.patch.yml` (bundle layer defaults to `disabled: true`; marketplace installs need only this step too):

   ```yaml
   - id: dsh-approval-feishu
     disabled: false
     config:
       receiveId: ou_xxxx            # your open_id (DM approvals); or a group chat_id (oc_…) for group approvals
       # cli: /Users/you/.local/bin/lark-bot   # bot-identity lark-cli; defaults to lark-cli on PATH
       # allowedOpenIds: [ou_xxxx]   # only these people may tap buttons; empty = no restriction
       # timeoutSeconds: 600         # approval wait timeout (default 10 minutes)
       # onTimeout: rejected         # timeout = reject; set to unavailable to hand back to downstream (e.g. an open panel)
       # answerLocally: race         # race: local panel and Feishu run in parallel, first wins; fallback: local only after Feishu fails/times out
       # lang: zh                    # card language zh/en
   ```
4. Restart DSH. The log line `dsh-approval-feishu: active: approvals go to open_id ou_…` means it's live; before configuration it stays at `waiting for configuration` (and takes over no approvals).

### Getting your open_id

```bash
node bin/find-open-id.mjs --cli ~/.local/bin/lark-bot
# then find the bot (app name) in Feishu and send it any DM
```

The script prints your `ou_…` and a ready-to-paste config snippet.

## From scratch: getting approval cards into your Feishu

The plugin only "forwards approvals" and "receives button taps"; on the Feishu side you first need **a bot that can send and receive messages**.

### One-command setup (recommended, QR codes all the way)

With the plugin installed (marketplace or source), run once in a terminal:

```bash
node ~/.dsh/profiles/<your-profile>/node_modules/dsh-approval-feishu/bin/setup.mjs
```

The script turns Feishu-side wiring into two scans and one pick:

1. **First scan** — a QR code appears in the terminal; scan with the Feishu app to create/authorize the bot application (the raw link is printed too, so you can open it on a computer instead)
2. **Second scan** — authorize with your own Feishu identity; the script then fetches your open_id directly and lists your groups
3. **One pick** — where approval cards go: DM to you (default) or a chosen group; and whether only you may tap buttons

The script then **writes the config straight into the chosen profile's `cordis.patch.yml`** (backing up the original as `cordis.patch.yml.bak-setup`, safe to re-run), sends a test card and listens for your tap to verify the whole path. Restart DSH and it's live.

Any time, run `node bin/setup.mjs --status` to see the plugin's runtime state (active/passive, consumer process health, last error) — no need to dig through host logs.

Don't want QR codes, or your org policy forbids user authorization? Skip step two: sending the bot a DM also yields your open_id; the manual flow is below.

The following is the manual equivalent of each script step — useful if you want to understand the mechanics or need to debug a failed run.

### Manual flow

### ① Create a Feishu app (custom enterprise app)

1. Open the [Feishu Open Platform](https://open.feishu.cn/) → **Developer Console** → create a **custom enterprise app**; note the `App ID` (starts with `cli_`) and `App Secret`.
2. Under **Add app capabilities**, enable **Bot**.
3. Under **Permissions & Scopes**, grant:
   - `im:message` (send/receive messages; needed to send and rewrite cards)
   - `im:message:readonly` (required to receive `card.action.trigger` button callbacks)
4. Under **Events & Callbacks**:
   - Subscription method: **Receive events via long connection** (no public callback URL needed)
   - Add the event **`card.action.trigger` (card callback)** — without this, button taps never reach the plugin
5. Under **App Release → Version Management & Release**, create and publish a version; the **availability scope** must include yourself (otherwise you can't find the bot).

### ② Install and log in to lark-cli

lark-cli is the official Lark CLI (npm package [`@larksuite/cli`](https://www.npmjs.com/package/@larksuite/cli)); the plugin uses it to send and receive Feishu messages:

```bash
npm install -g @larksuite/cli    # requires Node ≥ 22 on PATH
```

Note: lark-cli's launch shim depends on `node` being on the system PATH. If the DSH host's PATH lacks Node (DSH's bundled runtime isn't on the system PATH), inject it explicitly in a wrapper script (see below). Initialize with the credentials from step ① (Secret fed via stdin so it never appears in process lists):

```bash
lark-cli config init --app-id cli_xxxxxxxx --app-secret-stdin --brand feishu
# paste the App Secret, press enter

lark-cli auth status        # identities.bot should be ready
lark-cli doctor             # overall health check
```

If lark-cli on this machine also serves **you** (user identity), give the bot its own config directory with a two-line wrapper (point the plugin's `cli` config at it):

```bash
cat > ~/.local/bin/lark-bot <<'EOF'
#!/bin/sh
export LARKSUITE_CLI_CONFIG_DIR="$HOME/.lark-cli-dsh-approval"
# If node isn't on the system PATH (DSH bundled runtime), uncomment and adjust:
# export PATH="/opt/homebrew/bin:$PATH"
exec "$HOME/.local/bin/lark-cli" "$@"
EOF
chmod +x ~/.local/bin/lark-bot
# Before first use: LARKSUITE_CLI_CONFIG_DIR=~/.lark-cli-dsh-approval lark-cli config init ...
```

### ③ Install the plugin and configure the recipient (or just use setup.mjs above)

The plugin is enabled by default and sits in "silent standby" once installed. **The only config source is the plugin's `config` in the profile's `cordis.patch.yml`** (empty `receiveId` = takes over no approvals).

> Why no config file option? DSH pre-fills every default from the plugin's exported schema before handing config over, so any "external state file fallback" gets shadowed by defaults (a v0.2.x lesson). Config therefore goes only through the profile patch — the path officially supported by DSH and verified on real runs.

Where cards go is decided by `receiveId`:

- **DM to you** (recommended): `receiveIdType: open_id` + your open_id. To get it:

  ```bash
  node <plugin-dir>/bin/find-open-id.mjs --cli ~/.local/bin/lark-bot
  # send the bot a DM in Feishu; the script prints ou_… and a config snippet
  ```

- **To a group**: add the bot to the group, `receiveIdType: chat_id` + the group's chat_id (list with `lark-cli im +chat-list --as bot`).

```yaml
- id: dsh-approval-feishu
  disabled: false
  config:
    receiveId: ou_xxxx            # the open_id from above, or an oc_ group id
    cli: /Users/you/.local/bin/lark-bot   # bot-identity lark-cli; defaults to lark-cli on PATH
    allowedOpenIds: [ou_xxxx]     # strongly recommended: only you may tap
```

### ④ Restart DSH and verify

After restarting, watch the DSH log: `dsh-approval-feishu: active: approvals go to open_id ou_…` means it's connected. Then, in any session, make DeepSeek do something that needs approval (e.g. writing outside the workspace): an orange approval card should arrive in Feishu within seconds. Tap 「✅ Allow once」 and the command continues with the card turning green; tap 「❌ Reject」 and the operation is refused with the card turning red.

### FAQ

| Symptom | Cause & fix |
|---|---|
| Can't tell if the plugin is unconfigured, passive, or its consumer is crashing | Run `node bin/setup.mjs --status` (or read `~/.dsh/dsh-approval-feishu.status.json`): `state` is passive/active, `consumer` is running/restarting, `lastConsumerError` has the crash reason |
| Log stuck at `waiting for configuration` | `receiveId` unset or empty; configure per ③ |
| Card won't send, log shows `lark-cli failed (99991672…)` or `missing_scopes` | App scopes incomplete; grant the scopes listed in `missing_scopes` in the developer console |
| Card arrives but taps do nothing | `card.action.trigger` isn't subscribed in the console, or long-connection delivery wasn't selected; after subscribing, no plugin restart needed — the consumer reconnects on its own |
| A tap from someone else took effect | `allowedOpenIds` not configured; configuring it is strongly recommended |
| Can't find the bot | App version not published, or you're outside its availability scope |
| Approval left untapped, session stuck | Auto-rejected after the default 10-minute timeout (fail closed); tune with `timeoutSeconds` |
| **Card button taps do nothing** | Debug in order: ① `node bin/setup.mjs --status` → `lastCardAction` — an entry means the tap reached the plugin (`blocked-by-allowedOpenIds` = tapper not allowlisted; `stale-card` = card expired); ② no entry → run `lark-cli event consume card.action.trigger --as bot` manually and tap again — still nothing means the developer console lacks the subscription: **Events & Callbacks → add `card.action.trigger` (long connection) → publish a new version**; ③ events arrive and the plugin is active but DSH doesn't resume → check whether the DSH session shows resumed (in race mode, panel and Feishu are first-come-first-served) |

## Behavior details

| Scenario | Behavior |
|---|---|
| Tap "Allow once" | This tool call proceeds (`allowed-once`); card turns green and shows who decided |
| Tap "Reject" | This tool call is refused (`rejected`); card turns red |
| Timeout | Default `rejected` (fail closed); with `onTimeout: unavailable`, handed back to the downstream answerer |
| Session cancelled/aborted (signal abort) | Result `cancelled`; card turns gray |
| Plugin restarts with pending approvals | All finish as `cancelled`; cards turn gray |
| Tap on a card from an old process | Card is marked "stale"; current state unaffected |
| Local panel decides first (`answerLocally: race`, default) | Returns immediately with the panel result; the Feishu card is rewritten to "decided in DSH panel" |
| Feishu decides first (`answerLocally: race`, default) | Returns immediately and sends a cancel signal to fold the local panel's approval prompt |
| No open panel / no downstream answerer | Waits on Feishu only, same as single-channel |
| Card send fails (CLI missing, network, …) | Logs and `next()` delegates to the downstream answerer; the panel is the fallback |
| Multiple concurrent approvals in one session | Each request gets its own card with an independent credential (rid) |
| Tapper not in `allowedOpenIds` | Tap ignored, logged |

Security defaults: **approvals allow exactly one call** (matching DSH semantics); button tappers are unrestricted by default — set `allowedOpenIds` to yourself.

## Development

```bash
pnpm check        # tsc --noEmit + vitest + tsdown
pnpm test         # 32 unit tests (card construction, full approval-bridge flow, session info extraction, config validation)
```

Structure: `src/index.ts` (plugin entry & wiring) · `src/answerer.ts` (approval → card → button bridge) · `src/card.ts` (card JSON) · `src/lark.ts` (lark-cli wrapper & event consume loop) · `src/session-info.ts` (extracts tool call args from session logs) · `src/config.ts` (config schema).

Design references: the answerer waterfall of `@deepseek-ai/dsh-user-approval` (`ctx.on('approval/request', …)`, dispatched up the scope chain), and lark-cli's card callback docs (`card.action.trigger`, WebSocket delivery, no callback URL needed).
