# Changelog

## Unreleased

- Credit Thoriq Akbar in the website footer, with a link to ta-0.com. Thanks @thoriqakbar0.

- Explain when to keep a recovery file and how to check a redacted copy.

- Bundle the rules, sequence tagger, and cue table in one embedded model file. Thanks @thoriqakbar0.

- Clarify how to redact a file before sharing it and restore private details in an AI reply on the redakt homepage. Thanks @thoriqakbar0.
- Loop the homepage demos and add copy buttons for Windows and Cargo install commands. The setup prompt button now shows the OpenAI, Claude, Cursor, and Gemini logos. Thanks @thoriqakbar0.
- Bring the local model, recovery workflow, installation, privacy, and support together on the redakt homepage. Thanks @thoriqakbar0.

## 0.0.7 - 2026-11-21

- Save encrypted recovery data by default for plain-text redaction. Use `redakt --reverse` to restore placeholders in local text or on another machine with the recovery file and its code. Use `--irreversible` for numbered labels without recovery files. Thanks @thoriqakbar0.

- Refresh the redakt website with animated examples for environment secrets and personal data, a local prompt workflow, and one copyable setup prompt. Thanks @thoriqakbar0.

- Install prebuilt redakt binaries on Linux, macOS, and Windows with scripts that verify release checksums. Thanks @thoriqakbar0.

## 0.0.6 - 2026-11-21

- Redact personal information in English prose by default with a trained detector alongside the existing rules. This applies to both plain text and JSONL. Supplying `--weights PATH` runs the selected rules model with cue-based detection. Thanks @thoriqakbar0.
- Add `redakt update --check` and daily update notices on terminal stderr. Set `REDAKT_UPDATE_NOTIFY=0` to turn off automatic checks. Standalone Linux and macOS binaries can install verified GitHub updates in place. Windows checks provide a download link. Thanks @thoriqakbar0.

## 0.0.5 - 2026-11-21

- Add a redakt website with CLI install instructions, an interactive redaction example,
  and copyable prompts for Codex and Claude Code. The site serves Markdown on request and
  publishes a sitemap and agent guide. Thanks @thoriqakbar0.
- Rename the crate and CLI from `privacy-hygiene` to `redakt`. Thanks @thoriqakbar0.
- Accept non-UTF-8 model paths on Unix filesystems that support them and omit unreadable paths from diagnostics. Help and version now report a closed output pipe with exit status 1. Thanks @thoriqakbar0.
- Replace the Claude Code and Codex plugins with a copy-paste README prompt for any UTF-8 text file. Thanks @thoriqakbar0.

## 0.0.4 - 2026-11-20

- Add Claude Code and Codex plugins that use the local CLI to prepare redacted copies of text files and support logs for review. Thanks @thoriqakbar0.
- Replace detected private values with numbered labels such as `[NAME_1]` and `[EMAIL_1]`. Repeated values reuse their label within a document. JSONL span offsets still refer to the original text. Thanks @thoriqakbar0.

## 0.0.3 - 2026-11-20

- Write plain redacted text to stdout by default. Use `--jsonl` for JSON responses with match spans. Thanks @thoriqakbar0.
- Apply cue-based detection automatically in stdin and JSONL. Remove the `--contextual` flag from existing commands. Thanks @thoriqakbar0.

## 0.0.2 - 2026-11-20

- Mask cued street addresses before CRLF, trailing spaces or tabs, and additional punctuation, including the ideographic full stop. Preserve the delimiter.

- Mask valid day-first and month-first slash-formatted birth dates in contextual mode. Thanks @thoriqakbar0.

- Reduce model inference allocations with reusable backtracking storage and precomputed starting-character gates, and serialize CLI responses without intermediate JSON trees. Preserve detection results and per-record JSONL flushing. Thanks @thoriqakbar0.
- Add an independent hand-labelled synthetic corpus and repeatable CLI evaluation reporting per-category detection misses and false positives in default and contextual modes. Thanks @thoriqakbar0.
- Add opt-in contextual masking for additional cued names and addresses, labelled secrets, bank account numbers, and birth dates while preserving default detector output.
- Reduce matcher stack operations by keeping sequential instructions in the active execution state and stacking only alternative branches.
- Explain the ternary matcher in the README and simplify CLI installation, the redaction example, and the test command.
- Fix intermittent CLI test failures when invalid arguments close stdin before the test finishes writing.
- Add a project verification skill with CLI journeys, retained evidence, and Intel and Apple silicon cross-compilation checks.
- Document a verified Linux-to-macOS cross-build setup for Intel and Apple silicon using pinned cargo-zigbuild and Zig tools.
- Extend native ternary-gated matching to all seven original rule categories, add persistent JSONL inference, and record matched CPU/memory benchmarks; v2 artifacts require recompiling v1 weights.
- Keep the default tree Rust-only, with 289 frozen independent parity cases and compiler/benchmark reproduction on a separate branch.
- Make GitHub Actions manual-only and use documented local checks as the default PR verification.
- Keep only the standalone Rust detector and native ternary model; remove Python tooling, NPZ weights, rules and baseline experiments, datasets, and recorded results. Replace Python-dependent checks with native Rust CLI tests.
- Prepare Cargo installation and manually triggered, checksummed prebuilt binaries for Linux, macOS, and Windows.
- Add the project logo in SVG and transparent PNG formats and display it in the README.
- Prepare public-source licensing, contributor and security guidance, cross-platform CI, and dependency updates.
- Compare decompressed model payloads across platforms while preserving byte-identical recompilation checks within one environment.
- Add a native Rust executable that embeds and executes the compiled ternary SSN and phone model, with Unicode code-point spans, model validation, and Python parity checks.
- Keep the Rust application in `src/`, compiled artifacts in `models/`, and the Python reference runtime and compiler in `experiments/`; run them with `python -m experiments.ternary` and `python -m experiments.compile_ternary`.
- Document real-world rule failures on public specifications and blog pages, including card false positives and missed names and addresses.
- Add an optional, training-free ternary compiler and numerical SSN/phone detector with packed weights, Unicode spans, and reproducible parity tests.
- Add a dependency-free, training-free PII rules detector and character-preserving redaction CLI.
- Add 64 labeled synthetic scenarios, span and character-level scoring, behavioral tests, and a pinned official Privacy Filter CPU comparison.
- Record accuracy, runtime, artifact sizes, and contextual and international coverage limits.
- Optimize rule scanning and masking with unchanged measured outputs; add an optional grouped-expert CPU adapter and reproducible performance measurements.
- Group experiment tooling and optional dependencies under `experiments/`, with the detailed report under `docs/`.
