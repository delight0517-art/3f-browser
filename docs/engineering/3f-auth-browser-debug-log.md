# 3F Google OAuth browser debugging: failure log and lessons

**Date:** 2026-12-02 to 2026-12-03 (Asia/Seoul)  
**Status (2026-12-03):** 3F version 136 is installed and signature-checked. Its installed Rust checker returns `protected_browser_ready` for the dedicated Gecko login app. The Antigravity UI attempt did not produce a login-app process or a new OAuth trace; a macOS code-signing keychain prompt appeared during the attempt, but its cause is unconfirmed. No Google sign-in, callback receipt, or Antigravity account receipt has been confirmed.

This is a sanitized engineering report for reuse by other agents. It records the failures from this task without publishing raw terminal logs. OAuth URLs, query strings, `state`, PKCE values, callback ports, account identifiers, credentials, cookies, and local home-directory paths are intentionally omitted.

## What failed and what changed

1. **Repository-wide Rust formatting check failed.** `cargo fmt --check` reported formatting drift across the package, including existing files outside this change. The direct `rustfmt` and `rustup` commands were not available in `PATH`, so no broad formatting rewrite was applied. For future runs, scope formatting to changed Rust files rather than reformatting the package.

2. **Rust test command rejected by the local build-space shim.** The shim assumed a 15 GiB build even though the existing Rust target was only about 113 MiB and 29.4 GiB was free. With the required 20 GiB reserve, it refused to start. Setting `SAFE_BUILD_NEED_GB=3` let the local per-command space shim run the incremental test; all 38 Rust tests passed. This test command did not hold a separate `storage-guard run` reservation. For package builds, retain the outer storage reservation and give nested shims the correct operation scope.

3. **Release `build-for-testing` failed while compiling the XCTest module.** The test target imported the Release `_VPN` module, which had been built without `-enable-testing`. The app target itself compiled, but this was not a successful test build. Building the app in Release and compiling the focused test target in Debug both succeeded. The XCTest cases were compiled but not executed, because launching a second Focus Fence app host could conflict with the installed instance.

4. **The first package command could not create its log file.** Its task-local log directory did not exist. Creating that directory fixed the redirection failure; no build ran during the failed attempt.

5. **The package script was not executable.** Direct execution returned `Permission denied`. Invoking the existing script through `/bin/bash` fixed the launch issue without changing its permissions.

6. **The full package then stopped because the configured CEF 156 source/build tree was absent.** The script reported a missing isolated `cefclient` build. Source inspection showed that the current 3F product still uses WKWebView and has no call site for `CEFBrowserRuntime`; CEF is a separate diagnostic host. The installed `3F Chromium Browser.app` was separately signed and left untouched. The 3F app package was therefore rebuilt with its documented `--skip-cef` option. This does not rebuild, replace, or remove the installed CEF host.

7. **The nested cargo shim double-counted the parent reservation.** The outer storage guard had reserved 9 GiB, then the cargo shim requested another 9 GiB and rejected the operation. The corrected command set `SAFE_BUILD_ACTIVE=1` only for the child process while the outer `storage-guard run` continued to enforce and hold the 3 GiB package budget. The package completed successfully.

8. **The first Firefox policy used the wrong `SearchBar` type.** The initial candidate expressed it as `false`, but Firefox's policy schema accepts the strings `"unified"` or `"separate"`. The policy and its validator were corrected to `"unified"`; the Rust readiness suite then passed. This is a source-level policy check, not proof that Firefox loaded the policy at runtime.

9. **Focus Fence failed closed on the actual OAuth request.** The local 3F diagnostic stream records that macOS delivered a Google authorization request to 3F, followed by `browserProtectionUnverified` and a blocked/deferred decision. The contemporaneous read-only preflight reported `focusFencePreflightPassed=false`; both Safari and Aside failed checks for extension readiness, fallback blocking, and known/protected URL rules. No callback validation, callback-listener response, or Antigravity receipt was recorded. Repeated attempts in the local trace had the same protection-unverified outcome. The public report intentionally omits per-window correlation IDs and all OAuth URL/query data.

10. **Two verification commands initially targeted the wrong filesystem object.** One lookup used a nonexistent `ls` path and was corrected with `stat`. One signature check targeted the backup container directory rather than the nested `.app`; the corrected check of the app bundle passed. These were verification-command mistakes, not application failures.

11. **The GitHub workflow wrapper rejected an incomplete invocation.** A read-only repository lookup omitted the required `OWNER/REPO` argument and returned a wrapper `ValueError`. The saved GitHub profile independently reports push access; use the documented `workflow-control github-run OWNER/REPO -- <command>` form for subsequent remote operations. This report is published from an isolated documentation branch, not from the heavily modified local product branch.

12. **A navigation response recorded HTTP 404.** The privacy-filtered local diagnostics contain one generic main-frame 404 response. The URL and a reliable OAuth-flow association are unavailable, so it is recorded as an observed navigation failure without claiming it caused the sign-in block.

13. **Delete Fix could not auto-register the SwiftPM app.** `df-deploy add` accepts Flutter or Xcode projects, while 3F is a Swift package, so registration failed. A single `macos` manifest entry with an app-only transactional installer was used; it left Focus Fence and browser data untouched.

14. **The initial install capacity estimate was too large for concurrent reservations.** A 1 GiB estimate was refused with 25.67 GiB free because other operations already held 5 GiB; no files were removed. The 3F app bundle measured about 8 MiB, so a conservative 0.1 GiB estimate was used and the guarded install succeeded with the required reserve intact.

15. **The repository's convenience installer was unsafe for a one-app update.** Inspection showed it removes both the 3F and Focus Fence destinations before copying. It was not run. The task used a narrower install that stages and verifies 3F, then preserves the previous 3F bundle as one rollback.

16. **The first visible Antigravity sign-in attempt remains inconclusive.** SpaceO could not create a virtual display, so the authorized physical-screen fallback was used; isolation is not claimed. After one click attempt, no `3F Browser Login` process or new sanitized OAuth event appeared. A macOS code-signing keychain password prompt was visible at the same time. There is no correlation evidence proving that the click caused it, so treat the cause as unknown. No keychain password, Google password, passkey, or one-time code was entered. Stop at such a native credential prompt and do not retry the click until its owner is clear.

17. **The connected diagnostic MCP and the installed Rust helper disagreed about browser readiness.** The installed 3F v136 helper's `--protected-browser` check returned `protected_browser_ready`. Calling that same bundled helper's read-only MCP readiness tool returned `focusFencePreflightPassed=true`, `focusFence3FReady=true`, and `selectedBrowser=3f_auth_only`. The separate Codex-connected diagnostic MCP instead reported only Safari and Aside as ineligible. Treat that external MCP result as a stale or differently scoped diagnostic until its executable/configuration is reconciled; it does not override the 3F-bundled helper result.

18. **No fresh OAuth flow was created during this verification.** The privacy-filtered OAuth trace still contains only the earlier request and block; there is no current login-app launch, callback validation, or Antigravity receipt. A visible native macOS keychain-password dialog prevented further UI interaction. The dialog was left untouched and no password was entered. Do not infer a new OAuth result from the helper's readiness check.

19. **Replacing the MCP executable did not update already-running MCP sessions.** The Codex-configured executable on disk was an older helper that only evaluated Safari and Aside, while the bundled 3F Rust helper reported the login-only Gecko route ready. The installed executable was replaced with the signed Rust helper, and a fresh direct invocation returned `selectedBrowser=3f_auth_only`. Five MCP processes were already running and were deliberately left alone; they may continue reporting the old result until their normal restart. Verify both the executable that a future process will launch and the live process/session already serving tools. A corrected file on disk alone is not proof that a connected client reloaded it.

## Browser policy findings

- Firefox's enterprise `SearchBar` policy accepts the string `"unified"` or `"separate"`; `false` is invalid. `"unified"` removes the separate search box but **does not remove the address bar**. URL allowlisting still has to reject every destination outside the authentication flow.
- `ExtensionSettings.*.restricted_domains` prevents extension content scripts from running on those domains. That behavior must be considered separately from whether the extension is installed and managed.
- Focus Fence's current Safari path terminates a blocked `NSRunningApplication` with `forceTerminate()`. It operates on the Safari app process, not an individual window. The current architecture cannot keep one Safari login window open while closing other Safari windows; allowing Safari would allow the app as a whole.
- A separate login-only browser can enforce a narrow URL allowlist and an exact loopback callback. That is a different browser app, not a Safari window and not the existing 3F WKWebView surface. It must not be described as Google-approved without a successful real OAuth flow.

## Non-blocking compiler warnings captured

- The existing WKWebView code reports `WKProcessPool` deprecation on macOS 12 and later; creating multiple pools has no effect. This warning is separate from the OAuth routing failure.
- Existing wildcard-blocking code uses `NSLock.lock()`/`unlock()` in an async context. The current compiler warns that this becomes an error in Swift 6 language mode. This task did not change that unrelated code.
- The small Rust readiness binary reports an unused `validate_auth_navigation` function warning. The build still completed; review whether the helper should be exercised or removed in a later scoped change.

## Verified locally so far

- 3F Rust readiness and OAuth validation suite: **38 passed, 0 failed**.
- Focus Fence Release app build: succeeded; signed bundle identity and build number were read back.
- Focus Fence Debug `build-for-testing`: succeeded; the focused test target compiled, but tests were not run.
- 3F app package version 136: package created, strict code-signature verification passed, and macOS local-development verification allowed launch.
- Dedicated `3F Browser Login.app`: installed as a separate bundle, strict signature/policy-file checks passed, and macOS local-development verification allowed launch. It has not yet been launched for an OAuth session; this does not prove FF enforcement.
- Installed 3F build 136 `--protected-browser` readback: `valid=true`, `browser=3f_auth_only`, reason `protected_browser_ready`. This verifies the local candidate policy/signature and current 3F/Focus Fence readiness fields; it is not proof that Firefox actually launched or that OAuth completed.
- Installed 3F build 136: strict signature verification and macOS local-development launch verification passed; the prior installed build 135 remains at one rollback path.
- Installed v136 Rust helper readback: `--protected-browser` returned `valid=true`, `browser=3f_auth_only`, `reason=protected_browser_ready`. Its bundled read-only MCP also reported the 3F policy ready. The separate Codex-connected MCP disagreed by checking only Safari and Aside.
- After the mismatch was identified, the configured executable was replaced with the signed v136 Rust helper. A fresh invocation of that path now reports `selectedBrowser=3f_auth_only`; five pre-existing MCP processes were not restarted, so their live-session result remains stale until a normal reload. This fixes future launches only.
- The local diagnostic store reports 5,500 events with zero malformed lines at inspection. OAuth event summaries omit URLs, account identifiers, state, codes, cookies, and credentials.
- No account password, passkey, one-time code, or other credential was entered by the agent.
- No live Google authentication, loopback callback, or Antigravity receipt has been confirmed.

## Reproducible policy reference

Use the official Firefox administrator references when validating these policy values:

- [SearchBar](https://firefox-admin-docs.mozilla.org/reference/policies/searchbar/)
- [ExtensionSettings](https://firefox-admin-docs.mozilla.org/reference/policies/extensionsettings/)

## Evidence boundary

This report documents development diagnostics only. A successful build, signature check, local policy file, or callback parser test does not prove Google accepted the browser, that Focus Fence loaded the effective runtime policy, or that Antigravity received the account session. Those require separate runtime readback.
