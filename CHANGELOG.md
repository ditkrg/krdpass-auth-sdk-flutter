# Changelog

## [1.6.1] - 2026-12-30

### Fixed

- A result that arrives after its sign-in was cancelled or timed out can no longer complete
  the next sign-in.
- `decodeTokenUnverified` returns a single `aud` the same way on both platforms.
- On Android, a configuration error keeps its own error code.
- Includes the 1.6.1 Android and iOS cores: ID token checks no longer fail on slow networks,
  a failed key download during `refreshTokens` no longer loses the session, a code exchange or
  refresh is never sent twice, and a signing key change no longer rejects valid tokens.
- The setup guide names the errors a stock `FlutterActivity` gives, and drops the `<queries>`
  step, which the core manifest already covers.

## [1.6.0] - 2026-08-18

Initial release.
