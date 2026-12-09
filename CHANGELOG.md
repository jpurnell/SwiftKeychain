# Changelog

All notable changes to SwiftKeychain will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-09

### Breaking for apps that enable a trait

- **The `OAuth` trait now needs swift-oauth 1.0.0-beta.18** (the requirement was `from:
  "1.0.0-beta.9"`; it is `from: "1.0.0-beta.18"`, still an open range). beta.18 is source-breaking
  for anything that uses swift-oauth's DPoP or JWS code, and `KeychainClientStorage` is not
  affected (it only implements `OAuthClientStorage`; no source change was needed here). What an
  app that enables `OAuth` takes on with it: DPoP proofs and request objects are signed ES384, not
  ES256, so a token bound to a P-256 key stops working; compact JWS, DPoP and request-object code
  goes through the SwiftSigning package (an app that builds signers or key rings adds
  `SwiftSigning` to its own manifest); base64url with padding is refused; swift-crypto must allow
  5.2.0 or later. ES384 is refused after 2027-06-08. swift-oauth's CHANGELOG has the full list.
- An app that enables neither trait is unaffected: the core still depends on Foundation and
  Security only, and nothing is resolved for a disabled trait.

### Changed

- The resolved dependency set moved with it (`Package.resolved` is tracked): swift-oauth
  1.0.0-beta.9 to 1.0.0-beta.18, swift-identity 0.7.1 to 0.16.0, swift-cli-kit-auth 0.4.0 to
  0.8.0 (the `CLIAuth` trait; 0.8.0's own notes say nothing public was removed since 0.7.0),
  swift-cli-kit 2.5.1 to 3.0.3, swift-crypto 3.15.1 to 5.2.0, plus SwiftSigning 0.3.0 and
  SwiftSecureFileStore 1.0.0 (new, from swift-oauth). Nothing in this package calls
  swift-identity, so its 0.15.0 passphrase change (`pbkdf2-sha512-c1`, `roundFloor` as a decode
  floor only) does not reach it.
- Verified: build and tests pass with no trait (51 tests), `OAuth` (61), `CLIAuth` (59) and both
  (69), on Swift 6.4.3. No test assertion changed.

## [0.3.0] - 2026-10-28

### Added

- `KeychainItem.label`: the name Keychain Access shows. `SystemKeychain` sends it as
  `kSecAttrLabel` on add and in an update's changes, and never in a query that finds an item, so
  items stored without one are still found and a new label renames rather than duplicates. `nil`
  (the default) leaves any stored label. Asked for by FleetWatch, whose "FleetWatch sign-in" and
  "FleetWatch Reporter" names were lost moving onto 0.1.1.
- One prompt for a burst of reads: `SystemKeychain(dataProtection:presenceReuse:)`. Off by
  default (each read asks, as in 0.2.0). With a window, the `LAContext` the first read
  authenticates is passed to the reads and replaces after it, which the Keychain doesn't ask
  again for. The window opens when the person confirms, doesn't slide, is capped at
  `SystemKeychain.maximumPresenceReuse` (five minutes), and ends on any refusal or
  `endPresenceReuse()`. Only the first read's prompt is shown. The context never leaves a lock,
  and each presence call runs inside it, so a concurrent burst asks once. Does nothing on tvOS
  and watchOS (design: `project/plans/completed/2026-10-28_OnePrompt03.md`).
- `InMemoryKeychain(presence:presenceReuse:now:)` and `endPresenceReuse()`: the same rule in
  memory, with a clock an app's tests can move by hand.
- The guide gained "Naming an item" and, under "Asking for the person", "One prompt for a burst
  of reads".

### Not verified

- That the Keychain really skips the second prompt. The test runner is unsigned, so it can't
  store an item that asks for the person; the evidence is Apple's `SecItem.h`. A signed app must
  confirm it.

## [0.2.0] - 2026-10-28

### Added

- Items that ask for the person: `KeychainItem.requiresUserPresence` and `presencePrompt`.
  `SystemKeychain` stores them under `SecAccessControl` (`.userPresence` over the item's
  accessibility class) and reads them with an `LAContext` carrying the prompt. Reading asks;
  replacing may; adding, deleting and listing don't. Refused before reaching the Keychain: one
  that synchronizes, one with no prompt (or a blank one), and any in the macOS login keychain,
  which can't honour access control (design:
  `project/plans/completed/2026-10-28_UserPresence02.md`).
- `KeychainError.cancelled` (the person dismissed the prompt) and `.authenticationFailed`.
- tvOS 17 and watchOS 10. Everything but user presence works there; tvOS has no
  LocalAuthentication and watchOS can't give a prompt a reason, so `SystemKeychain` refuses
  presence items on both. Asked for by SwiftMCPClient, which supports both and would otherwise
  have lost its stored credentials there when it moved onto this package.
- `InMemoryKeychain(presence:)`: answers prompts in an app's tests, so the "they said no" path can
  be tested without a person. Grants by default.
- The guide gained "Asking for the person", and shows SwiftIdentity 0.8.0's `Pepper(data:)` and
  `SealingKey(data:)` taking a key from `KeychainKey`.

### Changed

- **Breaking for exhaustive `switch`es over `KeychainError`**, which gained two cases. Nothing
  else breaks: `KeychainItem.init`'s two new parameters have defaults.

## [0.1.1] - 2026-10-28

### Fixed

- `KeychainKey.loadOrCreate` could lose a key. Two processes that both found no key both
  stored one, and the second store replaced the first; the first process then held a key that
  was no longer stored, and whatever it had sealed with it became unreadable. A new key is now
  only added, never stored over another, and the process that loses the race returns the
  winner's key. Found while moving SwiftPushInbox's `KeychainHistoryKey`, which already did this,
  onto the package.

### Added

- `KeychainAccess.add(_:as:)`: stores only if nothing is there and says whether it did.
  `SystemKeychain` (one `SecItemAdd`) and `InMemoryKeychain` implement it atomically. A default
  implementation reads and then stores, so a conformer written for 0.1.0 still compiles; it is
  not atomic, and the documentation says so.

## [0.1.0] - 2026-10-27

The first release. Closes Stack Map gap #7, "Keychain credential store".

### Added

- `KeychainAccess`, `KeychainItem` and `KeychainError`; `SystemKeychain` (the data-protection or
  login keychain) and `InMemoryKeychain`, held to one contract by the same tests (design:
  `project/plans/proposals/2026-10-27_SwiftKeychain.md`).
- `KeychainKey.loadOrCreate`: a 32-byte key, created and stored if missing; a stored item of
  the wrong size is refused rather than replaced.
- `KeychainTokenCache` (trait `CLIAuth`): swift-cli-kit-auth's `TokenCache` as one device-only
  item, in the login keychain by default. An empty token is refused; a stored item that isn't
  text throws rather than reading as signed out.
- `KeychainClientStorage` (trait `OAuth`): swift-oauth's `OAuthClientStorage`, one device-only
  item per connection, never synchronized. The account name is the `ConnectionID` as JSON with
  sorted keys. An item that doesn't decode throws rather than reading as not connected.
- A guide, "Choosing Where Secrets Live": accessibility classes, synchronizing (and why OAuth
  credentials never do), the data-protection and login keychains, access groups, keys.
- Traits `OAuth` and `CLIAuth`, off by default, for the swift-oauth and swift-cli-kit-auth
  conformances.

[Unreleased]: https://github.com/jpurnell/SwiftKeychain/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/jpurnell/SwiftKeychain/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/jpurnell/SwiftKeychain/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jpurnell/SwiftKeychain/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/jpurnell/SwiftKeychain/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jpurnell/SwiftKeychain/releases/tag/v0.1.0
