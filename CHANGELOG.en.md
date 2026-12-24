# Changelog

This file records how dsh-0-tools has evolved. **The README describes only the current state** —
read it to learn what the tool does today; read this to find out when a feature was added and why.

Installers and release notes for each version: [Releases](https://github.com/ai-yukin/dsh-0-tools/releases).

---

## What's New in v1.17.4

**Key detection no longer guesses: `pk-` SiliconFlow keys are supported, unknown formats ask you to pick a provider, and overwriting a key requires confirmation.**

- Fixed a gap in v1.17.3: SiliconFlow's new key system issues `pk-` prefixed keys (e.g. `pk-mkq...`), but only `sk-` was recognized, so a `pk-` key fell through to the Zhipu fallback regex and **overwrote the Zhipu key with a SiliconFlow key** (a real incident); `pk-` is now recognized;
- Zhipu detection is now strict: 32 hex chars + `.` + at least 8 key chars. The old "any 20+ alphanumeric string is Zhipu" fallback is gone — that fallback caused the overwrite;
- Unrecognized formats no longer get guessed silently: a dialog asks which provider it belongs to (SiliconFlow / Zhipu / iFlytek / OpenRouter), and cancelling writes nothing;
- Replacing an already configured key now asks for confirmation and names the provider;
- The replaced key is kept as `prev_*` in the local backup, recoverable via "Export".

---

## What's New in v1.17.3

**Key rotation fix: longer SiliconFlow keys are no longer misidentified, and existing providers can take a new key directly.**

- Fixed an identification bug that blocked key rotation: after SiliconFlow's December 2026 key-system upgrade, keys got longer and the old rule (`sk-` plus 40-65 chars) no longer matched, so the key fell through to the Zhipu fallback regex and the UI wrongly said `already configured`. Detection now keys off the prefix only (`sk-`, excluding `sk-or-v1-`), with no length limit;
- When the provider is already configured, pasting a key now **overwrites that provider's credential** instead of being rejected — only credentials are written, model config and default model stay untouched, so no uninstall is needed;
- `guide/siliconflow.html` now covers the official 2026-12-10 notice: legacy keys stop working on 2027-01-01, the plaintext is shown only once at creation, and expiry should be left empty or set far out; also removed the earlier "everything under 9B is free forever" overstatement;
- The plugin never stores or uploads keys — a pasted key is written to your local DSH credentials only. No endpoint or model-list changes in this release.

---

## What's New in v1.17.2

**Wording fix: free-tier claims follow each vendor's own wording, and the README opens with a quick start.**

- iFlytek **Spark-X2.6-1.7B is officially "free for a limited time"** (0 CNY per million tokens), not permanently free. Corrected in the README, the model label in `lib/client.js`, `help.json`, `xinghuo.html` and `xinghuo-upgrade.html`;
- Fixed a wrong conclusion in `xinghuo-upgrade.html`, which implied 1.7B was permanent while 4B was temporary. Both are temporary; the plugin wires 1.7B because of the model itself, not its pricing;
- SiliconFlow's "15+ models under 9B, permanently free" narrowed to the **five models the vendor marks as permanently free** (Qwen3-8B, Qwen2.5-7B-Instruct, Qwen3.5-4B, GLM-4-9B-0414, DeepSeek-R1-0528-Qwen3-8B). 1.17.0 had already trimmed the catalog; the UI copy now follows;
- README (zh/en) now opens with a "Quick Start (30 seconds)": clone, install, configure one free model, start chatting;
- `help.json` bumped to `2026-12-23.2`; the `package.json` description no longer says "permanently free".

## What's New in v1.17.1

**Documentation patch: tutorial screenshots now match X2.6. Functionally identical to 1.17.0.**

- Re-took the model-square screenshot in Xinghuo step 2 with the **Spark-X2.6-1.7B** card (1M context, 0 yuan per million tokens, "API" button); the old X2.5 image is removed;
- Re-took the "model detail page / API call" screenshot so the model name and release date (2026-11-10) match the live page;
- Fixed a broken image reference left by 1.17.0: the guide briefly pointed at an X2.6 screenshot that had not been committed yet, which 404'd online;
- `help.json` bumped to `2026-12-21.2`; the upgrade badge and latest-version field now point at 1.17.1. From this release the bundled `help.json` matches production (the 1.17.0 zip still carried the 2026-10-12 copy).

## What's New in v1.17.0

**All four free-model channels were re-checked. Three of them looked fine but were not.**

### 1. iFlytek: X2.5 retired, moved to X2.6-1.7B

iFlytek announced that **Spark-X2.5-1.7B / X2.5-4B / X2-Flash were retired on 2026-12-16 10:00 (UTC+8)**,
and the 293B Spark-X2.5 was retired on 2026-11-24. The free tier is now **Spark-X2.6-1.7B**
(0 CNY per million tokens, 1M context).

This is the second iFlytek migration in three months (v1.16.0 moved Spark Lite to X2.5), so the
retired-model list now records all five historical ids; users still on an old model get the red
notice, and it clears itself once they move to X2.6.

> `Spark-X2.6-4B` is only *temporarily* free — never market it as permanently free. This plugin only wires 1.7B.

### 2. OpenRouter: the old "free pool" was actually paid

`openrouter/auto` is a **paid router**: it bills at the routed model's list price. The real free
entry point is `openrouter/free` (Free Models Router, picks randomly among free models only, pricing all zero).

- Model id: `openrouter/auto` → **`openrouter/free`**
- Free tier: **50 requests/day**, raised to 1000/day after a cumulative $10 top-up
- Still 200K context, text + image input

### 3. Zhipu: vision model generation bump

`glm-4v-flash` is no longer in the official free list; replaced by **`glm-4.6v-flash`**.
Text side stays `glm-4.7-flash` (200K, input/output/cache all free).

### 4. SiliconFlow: free list expanded

Was a single `Qwen/Qwen3-8B`; now five permanently free chat models:
`Qwen3-8B`, `Qwen2.5-7B-Instruct`, `Qwen3.5-4B`, `GLM-4-9B-0414`, `DeepSeek-R1-0528-Qwen3-8B`.

### 5. DSH 0.3: interface-level audit passed, install gate opened

Static audit of the `@deepseek-ai/dsh@0.3.0-rc.4` packages: all four integration points still exist.

| Dependency | Status in 0.3.0-rc.4 |
|---|---|
| `window.__ModuleLoader__` loading protocol | Present (`dsh-client-modules`) |
| Sidebar slot `sidebar.footer.action` | Present (`dsh-client-ui-cordis`) |
| Settings slot `settings.section` | Present (`dsh-client-ui-settings-models`) |
| `settings.describe/mutate/update`, `credentials.describe/set` | Present (`dsh-api-settings-controller`) |

None of the 0.3 breaking changes (removed `agent-loop` factory, declarative `agents`, session
projection split) are used by this plugin.

So:

- `peerDependencies` → `@deepseek-ai/dsh": ">=0.1.5 <0.4"`
- Installers now block `0.4+` instead of `0.3+`
- Two conflicting peers relaxed: `react` → `>=18.2.0 <20` (0.3 ships React 19), `cordis` → `>=4.0.4 <5`
- **No full runtime regression on 0.3 yet**; the README states exactly that.

### 6. Installers: Node ≥ 24.9 check

DSH 0.2.2+ requires **Node.js ≥ 24.9**; older Node installs fine but fails to boot.
`install.bat` / `install.sh` now read `node -v` and block with upgrade guidance when the DSH version needs it.

---

## What's New in v1.16.3

**After you switch to the new iFlytek key, the red "model retired" notice now clears itself.**

The notice used to appear whenever an iFlytek provider was configured at all — which
stayed true after you pasted the new key, so it kept showing and made it look like the
switch had failed. It now compares the model actually in your settings: the notice stays
while the old model is still configured and disappears once the new one is in place,
replaced by a single "讯飞星火模型已经完成更新" line.

**Also tidied up the settings page structure:**

- The help center and the about panel are merged into one card (they answered the same
  questions, so splitting them forced needless scrolling and showed the version twice);
- The help center is now a single block: project / version / author / WeChat / feedback on
  one line, with DSH official resources and API Key backup below;
- Added "关注作者公众号", which shows a QR code;
- "精选资料" is now "工具资料", listing only the repository and the issue tracker.

## What's New in v1.16.0

**iFlytek Spark has a new model — existing users need to authorize their current key once (about 2 minutes).**

iFlytek delisted the previous free model (Spark Lite). The currently-free model is
**Spark-X2.5-1.7B** (1M context, 0 CNY per million tokens).
**The old and new credential systems are unrelated**, and the plugin cannot rewrite your
config automatically — you need to authorize on the official site and paste the new key back.

**Full illustrated guide (with a way to tell which page you need)**:
[Existing users](https://ai-yukin.github.io/dsh-0-tools/guide/xinghuo-upgrade.html) ·
[New users](https://ai-yukin.github.io/dsh-0-tools/guide/xinghuo.html)

**Three steps (existing users)**:

| Step | What to do |
|---|---|
| 1 | Log in, open the left sidebar **「模型服务」→「API Key 管理」**, find the key you already have, click **「授权管理」** |
| 2 | Tick **`Spark-X2.5-1.7B`** in the dialog, then click **「确认授权」** |
| 3 | Back on the list, click **「复制」** for that row, and paste the `ak-`-prefixed key into the config center |

⚠️ **Do not tick `Spark-X2.5` (293B)** — that one **costs money** (0.96 CNY per million input
tokens). The free one is `Spark-X2.5-1.7B`; the two sit right next to each other in the list,
so it's easy to click the wrong one.

> If you already followed the earlier guide, no need to undo anything — authorizing an extra
> model does no harm; just tick it.

> v1.16.0 does not change the DSH compatibility range (still `0.1.5` through `0.2.x`); all v1.15.0 and earlier capabilities are retained.

## What's New in v1.15.0

**Saying out loud that you need a new key.**

If you still had iFlytek configured after it was delisted, nothing told you so — the plugin
can't rewrite your config, and automatic routing quietly routed around it. Everything
"looked fine" while you were actually not using that model at all.

This release adds three layers of notice: the footer's new-version badge now **states the
reason** (not just a version number); the config center shows a **red box** for anyone still
configured with iFlytek, with a button straight to the guide; and the guide is split into
**two pages** (new users / existing users) so you can pick the right one — existing users take
about 2 minutes, with no re-registration and no new key.

> v1.15.0 does not change the DSH compatibility range (still `0.1.5` through `0.2.x`); all v1.14.0 and earlier capabilities are retained.

## What's New in v1.14.0

iFlytek's free model `Spark Lite` has been **delisted** (thanks to the report in
[Issue #2](https://github.com/ai-yukin/dsh-0-tools/issues/2)). The plugin now uses the
currently-free **Spark-X2.5-1.7B** (1M native context, 0 CNY per million tokens).

| Change | To |
|---|---|
| **Model** | `Spark Lite` (delisted) → **`Spark-X2.5-1.7B`** |
| **Endpoint** | → `https://maas-api.cn-huabei-1.xf-yun.com/v2` |
| **Model ID** | → `spark-x2.5-1.7b` |
| **Key format** | → a single `ak-`-prefixed string (no longer an `APIKey:APISecret` pair). The plugin auto-detects it — **just paste the new key** |
| **Capability ranking** | Re-ordered to match the new model's real ability, so **automatic switching picks models in the right order** |

⚠️ **If you configured iFlytek Spark before v1.14.0**: the plugin **will not rewrite your local
configuration automatically**, because the old and new credential systems are unrelated — you need
to replace the key manually (about 2 minutes). Until you do, automatic switching routes around the
unusable Spark provider — **everything looks fine in the UI, but you have not actually been using iFlytek**.

> v1.14.0 does not change the DSH compatibility range (still `0.1.5` through `0.2.x`); all v1.13.0 and v1.12.0 capabilities are retained.

## What's New in v1.13.0

Built around two ideas: **no interruption** and **no forgetting**.

| Capability | Details |
|------|------|
| **No interruption: switches now say why** | When the current model runs out of quota, gets its key rejected, times out, hits a rate limit, or returns a server error, the plugin switches to the best available model and tells you **which one you were on, why it stopped working, and what you are on now**. The notice stays up for 60 seconds instead of 10 — the old 10-second window was too short to actually notice. |
| **No forgetting: switch log survives restarts** | Every automatic switch is recorded with time, reason, and direction. The config center shows the last 10 entries for up to a week. Free models commonly "work in the morning, run out by afternoon" — you need to see **how many times you were switched today and which channel needs more quota**, not a toast that vanishes. |
| **No forgetting: automatic routing on by default** | Previously you had to go turn it on in settings. Now it is on for new installs, with a one-time note explaining why it is on and how to turn it off. **If you explicitly chose manual switching, you stay on manual** — your choice is never overridden by a default. |
| **No forgetting: errors stop being silent** | After a switch, the plugin points at the next actionable step (re-test in the config center) instead of just reporting a fait accompli. |

> v1.13.0 does not change the DSH compatibility range (still `0.1.5` through `0.2.x`) or the health-check criteria.
> All five v1.12.0 capabilities (version check, latency persistence, config rollback, error guard, DSH version display) are retained.

## What's New in v1.12.0

| Capability | Details |
|---|---|
| **Automatic update check** | The plugin compares its version against the published one remotely. When a new release exists, a `⬆ 有新版 vX.X.X` badge appears in the footer, links straight to the Release page, and lists what changed. Click `✕` to stop being reminded about that version — a newer release will remind you again. No forced pop-ups; upgrading is your call. |
| **Speed-check history survives restarts** | The last five latency samples per model are persisted, so reopening DSH reuses them instead of starting from scratch. They expire after 24 hours — free-model quota state changes daily, so yesterday's verdict is worthless. |
| **Automatic rollback on failed writes** | Adding a free model takes three writes (credential → provider config → default model). If a later step fails, the earlier ones are rolled back automatically and you get a clear message, instead of a half-applied configuration. |
| **Global error guard** | Any error inside the plugin is captured, rate-limited to once per 60 seconds, logged to the console under an `[dsh-0-tools]` prefix, and stored locally with context. It does **not** swallow errors — DSH's own error reporting is unaffected. |
| **DSH version display** | The About card now shows the DSH version actually running alongside the verified support range, saving a round-trip when diagnosing compatibility. |

> **On "upgrade your DSH"**: this plugin only announces new releases of **itself**.
> DSH is DeepSeek's upstream software — a plugin has no standing to ask you to upgrade it.
> `v1.12.0` supports both DSH `0.1.x` and `0.2.x`, so **you do not need to upgrade DSH to use this plugin**.
