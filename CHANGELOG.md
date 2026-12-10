# Changelog

## [0.7.6] - 2026-12-10

### Fixed

- Read the JetBrains Central usage from Air CLI 3.0, which renamed the
  JetBrains Central CLI: `air limit --json` runs when `air --version` shows Air
  CLI, first from `~/.local/bin` and then from `PATH`, and `central limit
  --json` otherwise. The `central` wrapper that an upgrade to Air CLI leaves
  fails `limit`, so the JetBrains Central bars showed an error. Another tool
  named `air` never gets `limit`.

### Changed

- Updated the development and test baseline to Pi SDK 1.5.2, merged from
  upstream 0.8.0.

### Documentation

- The `--usage` smoke test runs Pi in print mode, and the README explains that
  the JSON line goes to stderr.

## [0.7.5] - 2026-11-27

### Fixed

- Read the snake_case keys that `central limit --json` prints from JetBrains
  Central 2.10 on. The JetBrains Central bars showed "Central limit response has
  no usage totals" instead of the budget.

## [0.7.4] - 2026-11-01

### Fixed

- Store the Claude cache entry under a new key. Pi sessions running an older
  release share the cache file and kept writing entries without the hidden
  session flag, so a reloaded session still drew the empty five-hour bar.

## [0.7.3] - 2026-11-01

### Added

- Quota bars now show the amounts behind the percentage when the provider
  reports them, in the footer and in `/usage`: the OpenRouter key limit in its
  reported currency, and Kimi and MiniMax windows as unlabeled counts. Central
  bars use the same compact amount format (`$1,250/$5,000`).
- Allow a user-confirmed, identity-bound Codex quota link for `openai` OAuth.
  Show real shared-plan percentages and reset times without forwarding the
  OpenAI token to the legacy endpoint. Stop polling if either identity changes.
- Added Vercel AI Gateway balance and lifetime-spend reporting through its
  documented key-authenticated Credits API.
- Added Fireworks AI current-month account spend reporting through its
  documented key-authenticated billing API, with explicit account selection when
  a key can access multiple accounts.
- Added xAI prepaid-balance and current-cycle-spend reporting through its
  documented Management API, with a model-less Pi `/login` provider for securely
  storing the separate read-only Management Key.

### Changed

- Quota percentages above zero but below 1% now render as `<1%` instead of `0%`.
- The footer no longer shows a provider's quota when the active model's
  `baseUrl` points at another host, such as a proxy, LiteLLM, or another
  gateway, because those requests do not spend that quota. OpenRouter regional
  hosts (`*.openrouter.ai`) still count as OpenRouter; models without a
  `baseUrl` keep provider-ID detection. Central detection still takes
  precedence.
- A model routed to OpenRouter or Vercel AI Gateway under another provider ID
  now shows that gateway's footer usage, fetched with the credential Pi sends
  for the model rather than the gateway provider's configured key.
- Updated the development and test baseline to Pi SDK 1.3.0 and Bun 1.4.3, and
  pinned `actions/setup-node` to v7.1.0.

### Fixed

- Hide the Claude session lane when the usage endpoint reports
  `five_hour: null`, as it now does for plans without a five-hour limit. The
  footer and `/usage` show only the weekly window instead of an empty 0% bar.
- Recognize `openai` ChatGPT OAuth with a neutral plan indicator and a usage
  settings link. Do not send its token to the incompatible legacy Codex quota
  endpoint or show subscription indicators for API-key accounts.
- Retry transient Fireworks `429`, `502`, `503`, and `504` responses once,
  respecting `Retry-After` and request cancellation.

### Development

- The extension entry point accepts optional `fetchFn`, `env`, and `cacheFile`
  dependencies; Pi still calls it with the API only. Extension tests inject them
  instead of replacing `globalThis.fetch`, run with an empty environment, use a
  private cache file each, and fail on any request they do not stub.

## [0.7.2] - 2026-09-17

### Added

- Show Central quota for a model whose base URL is a JetBrains AI Platform LLM
  route (`api.jetbrains.ai` or the staging host, under `/llm/` or
  `/user/v5/llm/`). Such a model spends the Central quota without passing
  through the Wire proxy, as JetDesk's direct xAI route does.

## [0.7.1] - 2026-09-04

### Changed

- Label the monthly Central credit-limit bar as `M` instead of the generic
  budget label `B`. The locally tracked daily limit remains `D`.

## [0.7.0] - 2026-09-04

First `@jetserge/pi-usage-bars` release, forked from
[hknet/pi-usage-bars](https://github.com/hknet/pi-usage-bars) 0.6.0.

### Added

- Detect any active model routed through the JetBrains Central Wire proxy and
  show Central quota instead of the underlying provider's direct subscription
  quota.
- Render the Central budget and today's locally tracked spend as two quota bars,
  including dollar amounts and reset countdowns.
- Track today's spend from positive deltas in `central limit --json`, following
  the same local-snapshot model as JBCentralGUI.
- Reset the daily baseline when the Central account or allowance period changes,
  using a local hash instead of storing account details.
- Add `/central-daily-limit` and `~/.pi/agent/usage-bars.json` configuration for
  the daily spending limit. The default is $50.
- Reject malformed daily-limit configuration without overwriting the user's
  file.
- Verify the real npm tarball before publishing.

### Changed

- Publish tagged releases through npm trusted publishing with GitHub provenance.
  The initial version remains a one-time manual publish.

## [0.6.0] - 2026-08-29

### Added

- Added Baseten current calendar-month credits-used reporting through its
  documented key-authenticated billing usage API. Baseten has no documented
  remaining-credit or quota percentage in this API, so the extension renders
  only the reported usage.

### Changed

- Updated the development and test baseline to Pi SDK 0.84.4.

## [0.5.0] - 2026-08-22

### Added

- Added a `--usage` extension flag that prints one JSON line for the active
  provider and exits, providing a non-interactive Pi loader, credential, and
  endpoint smoke test.

### Changed

- Raised the minimum supported Pi version from 0.81.1 to 0.84.2; older Pi
  releases are no longer claimed or tested as compatible.
- Namespaced the footer status and inter-extension usage update event to avoid
  collisions with other Pi extensions. **Breaking for event consumers:**
  listeners using the previous undocumented `usage:update` event must switch to
  `@hk_net/pi-usage-bars:update`.
- Bounded the `/usage` provider viewport, expanded only the selected provider,
  and added the configured page-up/page-down navigation bindings for smaller
  terminals.
- Removed redundant active-model checks on every turn in favor of Pi's
  `session_start` and `model_select` lifecycle events.
- Cancelled an obsolete in-flight provider request immediately when the selected
  model provider changes, allowing the new provider to refresh without waiting
  for the old request timeout.
- Isolated and documented the current Pi OAuth source-label compatibility check.
  Pi 0.84.2 exposes `AuthResult.source` as a human-readable label but no public
  typed credential discriminator, so Claude subscription detection must
  currently recognize the `"OAuth"` label.

### Tests

- Added lifecycle coverage for shutdown and replacement-session cancellation,
  repeated-start interval cleanup, `/usage` closure cancellation, model changes
  during active polling, and model-selection event wiring.

## [0.4.5] - 2026-08-22

### Changed

- Marked Pi's host-provided SDK packages as optional wildcard peers, preventing
  npm from installing a redundant Pi SDK dependency tree for this package.

## [0.4.4] - 2026-08-22

### Documentation

- Clarified that Kimi For Coding supports both Pi's Kimi Coding Plan OAuth login
  and API-key authentication.

## [0.4.3] - 2026-08-22

### Fixed

- Resolve kimi-coding OAuth credentials that Pi exposes only as a Bearer
  `Authorization` header (no `apiKey`), so the Kimi For Coding usage indicator
  no longer reports "auth resolution failed (configured authentication did not
  resolve a token)". Thanks to [@Rakkael](https://github.com/Rakkael) for the
  contribution in [#2](https://github.com/hknet/pi-usage-bars/pull/2).

### Changed

- Updated the development and test baseline to Pi SDK 0.84.2 while retaining
  runtime compatibility with Pi 0.81.1 and newer.

### Documentation

- Recorded Qwen Token Plan and Baseten usage-API research, including the
  conditions for revisiting provider support.

## [0.4.2] - 2026-08-13

### Fixed

- Added support for credit-based ZAI plan tiers that report `CREDIT_LIMIT` quota
  windows. Thanks to [@chrislucca](https://github.com/chrislucca) for the
  contribution in [#1](https://github.com/hknet/pi-usage-bars/pull/1).

### Changed

- Updated the development and test baseline to Pi SDK 0.84.1 while retaining
  runtime compatibility with Pi 0.81.1 and newer.

### Security

- Updated the Pi SDK development dependency chain to use `undici` 8.9.0,
  resolving the advisories affecting earlier 8.x releases.

## [0.4.1] - 2026-07-31

### Fixed

- Classify Codex quota windows by `limit_window_seconds` instead of assuming
  `primary_window` is always the session limit. Codex accounts that expose only
  a seven-day primary window now show it as Weekly and no longer display a
  fabricated `Session 0%` lane.

### Changed

- Updated the development and test baseline to Pi SDK 0.83.0 while retaining
  runtime compatibility with Pi 0.81.1 and newer.

## [0.4.0] - 2026-07-22

### Added

- Added Kimi For Coding quota support through Pi's `kimi-coding` credential and
  the first-party five-hour/weekly usage endpoint.
- Added separate MiniMax Global and China Coding/Token Plan support, including
  the current token-plan endpoint and legacy coding-plan fallback.
- Added provider-specific quota labels and support for MiniMax responses that
  expose an interval quota without a weekly quota.
- Added neutral MiniMax purchased-Credits balance rendering when a
  key-authenticated first-party response exposes a balance.
- Added OpenRouter account balance and daily/weekly/monthly key spend using the
  first-party Credits and Key APIs.
- Added OpenRouter per-key limit bars only when the key has a real configured
  credit limit.
- Added DeepSeek total, topped-up, and granted balance support through the
  official key-authenticated balance API.
- Added separate Moonshot/Kimi API Global and China available, cash, and voucher
  balance support.
- Added a typed financial-metrics roadmap for further balance/spend providers.
- Added provider parsing, regional routing, endpoint fallback, financial
  rendering, authentication lifecycle, and smoke tests.
- Added CI, reproducible installs, production auditing, and a maintainer release
  guide.

### Changed

- Treat MiniMax status `2062` as a neutral “No active Token Plan” account state
  rather than an API error; the cookie-only console balance endpoint remains out
  of scope.
- Expanded endpoint configuration documentation for Kimi, MiniMax, OpenRouter,
  DeepSeek, and Moonshot.
- Changed npm publishing to an explicit manual workflow so source tags cannot
  accidentally republish an already released version.
- Bumped the package version to 0.4.0.

## [0.3.0] - 2026-07-22

### Breaking changes

- Renamed the npm package to `@hk_net/pi-usage-bars`; install it with
  `pi install npm:@hk_net/pi-usage-bars`.
- Updated the minimum supported Pi release to 0.81.1.
- Removed Google Gemini CLI and Google Antigravity usage support, matching their
  removal from Pi 0.71.0.
- Refactored core usage orchestration to accept resolved provider tokens instead
  of reading or refreshing Pi credentials directly.

### Added

- Added ZAI Coding Plan (China) provider and quota endpoint support.
- Added abort-aware polling and provider requests.
- Added strict TypeScript checking, a current-Pi smoke test, pinned development
  dependencies, and reproducible npm installs.
- Added Pi package gallery image metadata and documented endpoint/security
  behavior.

### Changed

- Authentication now goes through `ctx.modelRegistry.getProviderAuth()`,
  allowing Pi to safely resolve and refresh credentials with its canonical
  locked credential store.
- Renamed Z.AI to the current Pi labels, ZAI Coding Plan (Global) and ZAI Coding
  Plan (China).
- Limited polling and custom `/usage` UI to interactive TUI mode.
- Made startup and model-change polling non-blocking and added complete session
  shutdown cleanup.
- Updated the selector to use typed TUI APIs, explicit render requests,
  abortable loading, and theme-safe invalidation.

### Fixed

- Fixed OAuth refresh failures on Pi 0.81.1 caused by the removed runtime
  `getOAuthApiKey` export.
- Fixed potential credential races and permission changes caused by direct
  `auth.json` writes.
- Fixed in-flight polling and selector requests surviving session shutdown or
  dialog disposal.

## [0.2.3] - 2026-06-10

### Fixed

- **`DynamicBorder` is not defined** — added missing import of `DynamicBorder`
  from `@earendil-works/pi-coding-agent`. This fixes the
  `DynamicBorder is not defined` error when calling `/usage`.

### Changed

- Updated repository URLs from `ajarellanod` to `hknet` in `package.json` and
  `README.md`.
- Updated README image URLs to point to the `hknet` repository.
- Updated LICENSE copyright to `ajarellanod (secondary: hknet)`.

### Removed

- Removed stale tgz build artifacts and `package-lock.json` from the repository.
- Removed `NOTE.md` compliance report (development artifact).

## [0.2.2] - 2026-06-10

### Fixed

- **Keybinding violation in `UsageSelectorComponent`** — replaced
  `getKeybindings()` with the `keybindings` parameter injected by
  `ctx.ui.custom()`. Per the Pi extension docs, custom components must use the
  injected `KeybindingsManager` directly rather than calling `getKeybindings()`
  or `setKeybindings()`. This fixes a compliance issue that could cause
  unexpected behavior under custom keybinding configurations.
