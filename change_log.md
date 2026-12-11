# Change log

Canonical project planning now lives in HowlProject. Protected M1
acceptance remains in docs/M1_ACCEPTANCE.md.


## 0.1.0 foundation

Added installable dependency-free CLI, strict JSON safety budgets and private
structured diagnostics, baseline tests, engine/environment research and M0/M1
tracking. No voice generation implemented and no model downloads performed.

## M1 bounded voice validation

Added explicit authorization/provenance and optional transcript requirements,
bounded immutable PCM WAV snapshots, private metadata CLI output and authority,
format, truncation, size, duration and filesystem regression coverage.
No engine integration or real synthesis has been performed.

## M1 provider contract and coordination

Added a minimal engine-independent provider protocol, private immutable requests,
explicit simulation results and a simulation-only narration coordinator. Invalid
scripts, authorization, references, unsupported settings and provider modes fail
before invocation. Provider failures are private with zero retries. Added 43
behavioral cases; the fake remains test-only. No real engine or timeout runner.

## Repository foundation

Owner selected MIT licensing. Added lightweight CI and GitHub Pages deployment
workflows with pinned action revisions and no model dependencies.
