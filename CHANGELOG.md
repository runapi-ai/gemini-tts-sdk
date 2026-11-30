# Changelog

## [python/v0.6.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.6.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.5.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.5.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.4.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.4.0) - 2026-11-04

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [js/v0.2.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.2.1) - 2026-10-28

### Changed
- Update development test tooling to Vitest 3 with Vite 6.
- Update development test tooling to Vitest 4.1.11 with Vite 6.4.4.


## [js/v0.2.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.2.0), [ruby/v0.2.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.2.0), [go/v0.2.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.2.0), [python/v0.3.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.3.0), [java/v0.2.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/java%2Fv0.2.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.


## [js/v0.1.4](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.1.4), [go/v0.1.4](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.1.4) - 2026-09-28

### Added
- Return usage.cost as a float USD amount on completed async Task query and webhook envelopes.

### Removed
- Remove the public Task billing object from Task envelopes.
  Migration: Read usage.cost on completed Task envelopes. Create, processing, and failed envelopes omit usage.


## [ruby/v0.1.5](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.5) - 2026-09-04

### Changed
- Update the `runapi-core` dependency range so this package remains installable with other current RunAPI Ruby SDKs.


## [ruby/v0.1.4](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.4) - 2026-08-18

### Changed
- Allow Ruby clients to install the core SDK release that adds persistent Files and multipart Uploads alongside this model SDK.


## [js/v0.1.3](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.1.3), [ruby/v0.1.3](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.3), [go/v0.1.3](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.1.3), [python/v0.2.2](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.2.2), [java/v0.1.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/java%2Fv0.1.1) - 2026-08-04

### Fixed
- Allow speaker configurations to omit accent, style, and pace.


## [python/v0.2.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.2.1) - 2026-07-29

### Fixed
- Point package documentation metadata to the current RunAPI Developer Docs.


## [go/v0.1.2](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.1.2) - 2026-07-28

### Added
- Expose persisted billing facts on task responses.

## [js/v0.1.2](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.1.2) - 2026-07-28

### Added
- Type task billing facts on task responses.

## [ruby/v0.1.2](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.2) - 2026-07-28

### Added
- Expose live pricing through the shared core SDK.


## [python/v0.2.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.2.0) - 2026-07-24

### Added
- Expose shared Files, Account, and Pricing resources plus typed Task Billing Facts through the Provider Client.


## [js/v0.1.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.1.1), [ruby/v0.1.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.1), [go/v0.1.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.1.1), [python/v0.1.1](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.1.1) - 2026-07-20

### Changed
- Validate that speaker configurations and dialogue turns are non-empty.


## [js/v0.1.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/js%2Fv0.1.0), [ruby/v0.1.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/ruby%2Fv0.1.0), [go/v0.1.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/go%2Fv0.1.0), [python/v0.1.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/python%2Fv0.1.0), [java/v0.1.0](https://github.com/runapi-ai/gemini-tts-sdk/releases/tag/java%2Fv0.1.0) - 2026-07-20

### Added
- Add multi-speaker text-to-speech with typed speaker, dialogue, task, and audio response contracts.
