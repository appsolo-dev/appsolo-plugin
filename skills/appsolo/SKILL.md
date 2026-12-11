---
name: appsolo
description: Entry point for the Appsolo MCP server, which runs mobile builds, store uploads, TestFlight and Play releases, store listings, subscriptions, push, analytics and crash reports. Covers connecting the server (OAuth or token), starting with the help tool, choosing the right skill for a goal, handling real human prerequisites, and delegated write permissions. Use when the user mentions Appsolo, asks what it can do, needs to connect it, or gives a mobile release or monetization goal that no more specific skill covers.
---

# Appsolo

**Codex / Claude Code authorization:** a connected `write` scope delegates operations within the user's request and current workspace role. Call the requested tool directly, omitting `approval`; do not ask for a dashboard code or repeat an authorization already given in this conversation. Preview consequential changes and verify their result. Enabling a write switch is allowed through its tool when the user authorized that setup. A read token or insufficient role still cannot write. The approval-code instructions below apply only when this connection actually returns `approval_required` or an approval `human_action` (for example a restricted or older server). ChatGPT keeps its in-chat controls and permissions.

Appsolo is an MCP server. Everything it does is a tool call; this skill only
gets you connected and pointed at the right skill.

**In ChatGPT** your tool list is short: the read tools, the in-chat cards, and
`build_start` and `build_retry`. You can look at anything the account can see and
propose a build. A person can also use the in-chat app's buttons to configure
apps and repositories, edit listings, manage support and send push notifications
with one in-chat preview and confirmation, without a copied dashboard code. Open it with `dashboard_open`;
the app's buttons keep their own permissions and are not model tools. Builds > CI
accepts App Store Connect .p8 keys, Play service-account JSON, iOS P12 certificates
and Android keystores by private direct upload. Never ask for private key bytes
or passwords in chat or tool arguments. The workspace panel can reveal an SDK
key or mint a scoped CI token privately; Builds > CI can explicitly register a
machine a person operates, after confirming the registration in its card. Builds > Sandbox
provides simulated-store controls for sandbox apps. The app also accepts push,
Git and RevenueCat credentials, private build environment values and outgoing
webhook setup. Its workspace panel offers private receiver addresses, one-time
webhook signing keys and SDK-key rotation/revoke, retaining the administrator role and one in-chat confirmation. Workspace notifications can also connect or replace Slack through a
private input, test the hook before saving, and disconnect it after review.
Support > Inboxes can privately connect Telegram, WhatsApp and SMS, update
channel credentials with an explicit replacement confirmation, and copy newly generated
inbound secrets privately. Never copy these values into chat or tool arguments.
Actions the app does not yet offer use a separately connected Codex or Claude
Code session. When a step needs a tool you were not given, relay
any `human_action` and never guess a tool name or call a hidden write.

## 1. Connect

Check first: call `appsolo:workspace_whoami`. If it answers, you are connected;
check its scopes, then continue below. A successful read proves the connection,
not that this host exposes the setup tools.

Otherwise connect it. Quickest, in the user's project on any machine with
Node.js 20 or newer: `npx appsolo@latest init`. It finds Claude Code and Codex,
adds the `appsolo-dev/appsolo-plugin` marketplace and installs this plugin in each
with their own commands, needs no token, and prints the steps for anything it
could not do. A session that was already open sees the plugin after a restart.
The page `https://swiss.remneys.com/start` says the same for any agent.

Or connect the server alone (the user runs this once):

```
claude mcp add --transport http appsolo https://swiss.remneys.com/api/mcp
```

Then `/mcp` -> appsolo -> Authenticate (a browser sign-in; OAuth, account-wide).
For CI or a machine with no browser, a workspace admin creates an `sk_mcp_…` token
and the server is added with
`--header "Authorization: Bearer $SWISS_KNIFE_MCP_TOKEN"`; the token is capped to
one workspace, a role and read/write scopes. Self-hosted: use your own origin plus
`/api/mcp`. The Claude Code plugin does all of this through its `.mcp.json`
(`SWISS_KNIFE_MCP_URL` overrides the origin). Codex:
`codex mcp add appsolo --url https://swiss.remneys.com/api/mcp`, then
`codex mcp login appsolo`; the Codex plugin does this for you.

`appsolo:workspace_whoami` returns your identity, role and scopes. A
`read`-scoped token cannot change anything; say so rather than trying.

**In Codex and Claude Code**, configuring builds is part of this plugin: discover
the exact schemas with `help {tool}` and use `app_create`,
`build_credentials_save`, `build_repo_connect`, `build_profile_upsert`,
`build_env_set` and `build_worker_register` as needed. Worker registration uses the connected admin permissions; no copied code is needed in Codex or Claude Code. Reuse the existing app and signing
keys when migrating from local fastlane. Continue with `ship-ios` and/or
`ship-android` for prerequisites, preflight, build and upload verification.

Codex may omit individual tools to fit its tool-list size limit. When a tool is
not listed, call `help {tool: "exact_name"}`, parse its `input_schema` JSON, then
use `tool_read {tool, arguments}` for reads or `tool_call {tool, arguments}` for
writes. These gateways preserve the target's real permissions and validation.
They do not accept app-only UI tools and are unavailable to ChatGPT connections.
A missing individual tool is not a reason to stop or ask the user to reinstall.

If those tools are missing and `help` reports the ChatGPT surface, this is a
ChatGPT connector even if the surrounding desktop app is Codex. Report that
connection mismatch instead of claiming the local plugin is ready for setup.
Do not change the server's client restrictions or bypass them to continue.

## 2. Discover tools with `help`

For a capability overview or a first-time tour, call `appsolo:help` with no arguments on the current connection. It lists the tool areas and the goals
with the recommended order of calls. With `goal`, `area` or `tool` it narrows to
one. Discover the current tool names rather than guessing.

For Google Play managed publishing on/off and publishing approved changes together, use `help {goal: "manage_play_publishing"}` and the submit-release skill. These actions use the signed-in Play Console browser workflow, not a Developer API mutation.

## 3. Pick the skill for the goal

| The user wants to                                          | Use                                          |
| ---------------------------------------------------------- | -------------------------------------------- |
| Set up the mobile SDK (Expo / React Native)                | `setup-sdk`                                  |
| Set up the SDK in native iOS or Android                    | `setup-sdk`, then `setup-native`             |
| Ship an iOS build to TestFlight                            | `ship-ios`                                   |
| Ship an Android build to Play internal testing             | `ship-android`                               |
| Edit store texts, translations, screenshots, age rating    | `store-listings`                             |
| Submit for App Review, phased rollout, promote to users    | `submit-release`                             |
| Products, subscriptions, entitlements, offerings, prices   | `monetization`                               |
| A customer's subscription, free grant, extension or refund | `monetization`                               |
| Which paywall users see, paywall drafts, paywall tests     | `monetization`                               |
| Push notifications (APNs / FCM keys, sending)              | `push`                                       |
| Events, funnels, subscription stats, crashes, error alerts | `observability`                              |
| Subscription charts over time (MRR, churn, trials)         | `observability`                              |
| Saved reports, cohorts, boards, anomalies, error merging   | `observability`                              |
| Support inbox, replies, teammates, people                  | `support-inbox`                              |
| Campaign links, install attribution, deferred deep links   | `attribution`                                |
| Onboarding screens and quizzes shown to new users          | `onboarding-funnels`                         |
| Export-compliance hold on a TestFlight build               | `ship-ios`                                   |
| Is revenue data arriving, one-time purchases               | `monetization`                               |
| Rehearse a release against a simulated store (sandbox)     | `sandbox`                                    |
| Build on this machine without a worker                     | `appsolo:help` with goal `ship_local_build`  |
| Save store or signing credentials                          | `appsolo:help` with goal `setup_credentials` |
| Anything else                                              | `appsolo:help` with `area`                   |

Workspace housekeeping with no skill of its own (tools, read `appsolo:help` with `area` for arguments): rotate an app's SDK key with `appsolo:app_key_rotate` (the old key stays valid as the previous key until you revoke it, so ship the new key in a build first; `appsolo:app_reveal_key` returns the new one), see and cut off connected assistants with `appsolo:connection_list` and `appsolo:connection_revoke`, change an app's attribution window, subscription transfer behavior or setup step with `appsolo:app_update`, and mint a scoped token for CI with `appsolo:app_token_mint` (`app_project_ids` up to 50 apps of one workspace; the role is clamped to yours and `roleClamped` says so). Delete an app only when the user asks for exactly that app: `appsolo:app_delete` with `dry_run` (the default) first, show what it would delete and its `blockers`, then the real call, which always needs a person's approval code (relay the `human_action`; it never touches a store). The app is hidden at once and its records are purged from 30 days later (the workspace's people records stay with the workspace); `appsolo:app_restore` brings it back until then. Members and invitations are in `support-inbox`. Key rotation, revoking a connection, deleting an app and minting a token change access to production data: perform them only within the user's explicit request, retaining existing authorization when the target and scope are already clear.

If two goals are mixed ("set up and ship", "ship and submit"), do them in that
order, one skill at a time.

## 4. Real human prerequisites

Some steps require a person or an external account action: accepting agreements, pairing a phone, granting store access or supplying facts for a legal declaration. A blocked call can return `error.details.human_action`, or a `human_action` beside the result: `{ who, what, url, why, verify_with }`.

Relay the actual required step and why it is needed. Pause only work that depends on it and continue independent authorized work. Do not repeat an unchanged refusal or bypass permissions. After completion, use `verify_with.tool` and continue when it passes. Reuse factual answers the user already supplied; ask only for missing facts.

Read the whole result: `approval_required: false` is informational, not a reason to stop or demand a dashboard code. A role or scope refusal requires the stated access; it cannot be solved by inventing an approval.

## 5. Plans

Call `appsolo:plan_get` once during setup. If `plan.slug` is `free`, tell the
person plainly: Free is test mode. Only test data is shown (sandbox purchases,
and events and crashes from debug, TestFlight and test builds); real
production traffic is accepted but locked (counts only, kept 14 days, then
deleted without a plan). Releasing to the stores on Free is a bad idea.

Before any production release (`submission_*`, a store upload, a rollout),
check `appsolo:plan_get` again; if still Free, say so and offer a plan from
`appsolo:plan_list`. Only after the person agrees, call
`appsolo:plan_request` with `plan`, `interval`, optional `note`, and
`confirm: true` (without `confirm` it only previews), then relay
`what_happens_next`.

When any tool answers `plan_limit`, tell the person what ran out
(`details.limit`, `cap`, `used`) and which plan lifts it (`details.lifted_by`),
and offer `appsolo:plan_request`. Never retry unchanged. Plans never affect the
app's SDK, purchases or push.

## 6. Authorization

Codex and Claude Code use the write access granted at connection time. The server checks current workspace membership, token role and allowed apps on every call. Carry out the user's request with the appropriate tools and verify the result. Omit `approval` on direct calls. Do not ask for another yes when the user already authorized the operation.

Use `approval_request` only to inspect a restricted connection's actual approval refusal. When `approval_required` is false, call the action directly. If it is true, relay the returned human step; never invent a code, session or permission. A supplied code is still verified even on a delegated connection.

## Rules

- Do everything a tool can do through the tools. Send the user somewhere, or ask
  them to do something by hand, only when a `human_action` says so.
- Retry tool failures only when `error.retryable` is true. For `rate_limited`, wait the full `details.retry_after_seconds` before retrying. A transport HTTP 429 can arrive without a tool envelope: use its `Retry-After` header or named wait, then retry a read once. When a write's outcome is unknown, read its state before another write. `invalid_request`: fix the arguments; `precondition_failed`: change the state first.
- Chats and cards on one connection share a request budget. Batch related reads for one app with `describe_data` then `query_data` (up to eight reads), reuse fresh answers and avoid parallel polling loops. Use `refresh:true` for an explicit refresh; it has a separate per-user/app quota.
