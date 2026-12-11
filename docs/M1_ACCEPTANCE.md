# Protected M1 acceptance

M1 acceptance: explicit consent and provenance; local bounded PCM WAV input
at most 10 MiB and 30 seconds; transcript supplied when required; short script
at most 500 characters (first smoke: “Hello, this is a test.”); one worker,
zero retries, at most 120 seconds total initialization and synthesis.
Actual model receives reference and transcript. Output must be nonempty PCM WAV
with valid sample rate/channels and positive bounded duration. Record model
revision, configuration, exit code, wall time, cgroup peak and swap usage.
A human must listen for content and voice resemblance; fake audio is insufficient.
Failure, timeout and cancellation must kill the whole process group/cgroup and
leave no published partial output. Lightweight regression must pass.

Do not begin M2 through M6 without owner approval. No milestone scope changes.
