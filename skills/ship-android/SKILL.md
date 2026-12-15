---
name: ship-android
description: Takes an Android app from a connected repo to a bundle on the Google Play internal testing track through the Appsolo MCP server (service account, upload key, preflight, build, upload, store check). Use when the user says "ship my Android app to Play internal testing", "upload my AAB to Google Play", "build the Android release", or a Play upload fails. Not for iOS (use ship-ios), store listings, production rollout, in-app products, or SDK setup (use setup-sdk).
---

# Ship an Android build to Play internal testing

**Codex / Claude Code authorization:** a connected `write` scope delegates operations within the user's request and current workspace role. Call the requested tool directly, omitting `approval`; do not ask for a dashboard code or repeat an authorization already given in this conversation. Preview consequential changes and verify their result. Enabling a write switch is allowed through its tool when the user authorized that setup. A read token or insufficient role still cannot write. The approval-code instructions below apply only when this connection actually returns `approval_required` or an approval `human_action` (for example a restricted or older server). ChatGPT keeps its in-chat controls and permissions.

Success: `appsolo:submission_upload_status` (platform `android`) says `uploaded`, meaning Google Play holds the bundle, and its `assignedBuildNumber` is the versionCode Google assigned. Our build status alone is not proof.

## Rules that never bend

- If a tool returns `human_action`, relay the required step and pause only the work that depends on it; continue independent authorized work. After the user completes it, call `verify_with`. Do not retry unchanged refusals.
- On restricted connections only, approval codes come from a signed-in human. Call `appsolo:approval_request` with the gated tool and your arguments, relay what it says, wait for the code, and send the same call again with it as `approval`. Never invent or reuse a code.
- Never generate a new upload key for an app Play already has one for, and replace a stored keystore only when explicitly requested; native write connections omit approval.
- Always `appsolo:ship_prerequisites` and `appsolo:build_preflight` before `appsolo:build_start`.
- Do not tell anyone to `npm install` swiss-build: it is not on npm. Its config is a plain object (see Step 3).
- In ChatGPT your model tools read status and propose builds. Use `appsolo:ship_prerequisites`, `appsolo:build_preflight`, `appsolo:build_get` and `appsolo:submission_upload_status` for status; `appsolo:build_start` and `appsolo:build_retry` only propose a build here. A person confirms a build in its card. The in-chat app also provides repository configuration and credential upload under Builds > CI, with current permissions and one in-card confirmation. App Store Connect .p8 keys, Play service-account JSON, iOS P12 certificates and Android keystores travel directly from that form to Appsolo, never through chat or tool arguments. For an IPA or AAB already built elsewhere, the person can use Builds > CI > Upload a built app, then review registration after the private upload. Registration verifies the actual binary; store upload remains a separate action. Open the app with `appsolo:dashboard_open`. Never ask for private key bytes or passwords in chat. For an operation the app does not offer, relay its `human_action`; use a separate connected Codex or Claude Code session for a missing write tool. Never call a hidden tool.
- In Codex and Claude Code, use delegated write access as described above. Do not request an approval code proactively.

## Checklist

Copy and tick:

```
- [ ] 1. Workspace and app found (adopt, never duplicate)
- [ ] 2. Play service account and upload keystore stored and valid
- [ ] 3. Expected upload-key fingerprint recorded
- [ ] 4. Repo connected, config present, private repo readable
- [ ] 5. ship_prerequisites ready: true, preflight_android clean
- [ ] 6. build_preflight has no blocking issue
- [ ] 7. Build succeeded
- [ ] 8. Uploaded to the internal track
- [ ] 9. Verified against Google Play
```

## Steps

1. **Find the app.** `appsolo:workspace_whoami`, then `appsolo:app_list`. Reuse the app whose package matches the project; keep its `app_project_id`.
2. **Credentials.** `appsolo:build_credentials_list`. Save the `play_service_account` (kind, `serviceAccountJson`) and, if the user has the upload key Play accepted, the `android_keystore`, with `appsolo:build_credentials_save`. Only for a NEW app with no upload key: `appsolo:build_android_keystore_generate`. Existing keys are preserved on ordinary retries; `replace: true` is only for a user-requested key reset. Then `appsolo:build_credentials_validate` for each kind. Recipes: read references/credentials.md.
3. **Fingerprint.** Record what Play expects with `appsolo:build_settings_set` (`upload_cert`) so a wrong key is caught before upload. If you do not know it, ask the user to read it in Play Console (App integrity); read references/credentials.md.
4. **Repo.** `appsolo:build_repo_status`; if needed `appsolo:build_repo_connect` (https URL). For a private repo, keep an existing GitHub App connection that can read it. Only use a `git_token` fallback when that connection cannot provide access; see references/credentials.md. The repo needs a `swiss-build.config.ts` default-exporting a plain object with `app.androidPackageName`. The Gradle project must read the `versionCode` / `versionName` properties the build assigns, or the number will not apply.
5. **Prerequisites.** `appsolo:ship_prerequisites` with target `play_internal`; fix every `failed` item, re-run until `ready` is true. `not_verified` items (Play declarations, draft-only app) are things no API can show; tell the user. Then `appsolo:preflight_android` (add `probe_store: true` to ask Google Play itself).
6. **Preflight.** `appsolo:build_preflight` with platform `android`; fix each `blocking` issue.
7. **Build.** `appsolo:build_start` with platform `android` (pass `version` on the first build of an app). Keep `ids.jobId`; poll `appsolo:build_get` until `succeeded` or `failed`. On `failed` read `appsolo:build_logs`. It is not idempotent: before calling it again check `appsolo:release_list`, or pass `cancel_previous: true`.
8. **Upload.** `appsolo:submission_upload_build` with `release_id` and `platform: "android"` (internal track only). Then `appsolo:submission_upload_status` (platform `android`) until `uploaded`. `blocked` carries a `human_action`: relay and stop. `failed` carries `failureReason`: see the table in references/pitfalls.md.
9. **Verify.** Final read from the store side: `appsolo:submission_upload_status` with platform `android` must say `uploaded` with an `assignedBuildNumber`; add `appsolo:release_overview` for the release. If it does not, say so; never report success from the build status.

## When it breaks

One line each; the full table is in references/pitfalls.md (read when any step fails).

- `version_code_already_used` -> final, not retryable: Play never accepts a versionCode twice. Start a new `appsolo:build_start` (fresh number); if the Gradle file hardcodes `versionCode`, make it read the assigned property first.
- `play_upload_key_mismatch` -> the bundle was signed with a different key than Play registered. Stop; human action: save the right keystore, or reset the upload key in Play Console. Never generate a new key for this app.
- Private repo, clone fails -> `git_token` (fine-grained, read-only Contents).
- Release in review on Play (`play_release_in_review`) -> wait, or the user chooses `replace_in_review`; that cancels the review, so it needs their say-so.
- `changes_not_sent_for_review` -> after a Google Play rejection Google sends no change for review by itself, and an upload is refused rather than queued. Relay the person's step (send the waiting changes for review in Play Console's Publishing overview; no API can), then retry the upload after they say it is done.

## Private build environment input

The in-chat app's Builds > CI environment form supports secret/sensitive/plain
values, UTF-8 text files, app/profile/workspace scope and environment targeting.
Values go directly to Appsolo after review; do not ask for a secret in chat
or put it into app tool arguments. Secret edits can keep the existing encrypted
value. Workspace variables require an unrestricted admin connection.
`build_env_list` with `include_values:false` returns metadata and versions;
reviewed native writes may pass `expected_version` to reject competing edits.
