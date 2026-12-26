<p align="center">
  <img src="assets/logo.svg" alt="redakt logo" width="240">
</p>

# redakt

Here’s a log I’d have some difficulty sending you.

```text
Password: demo-password
Password: another-example
Password: demo-password
```

I’d like to know whether I tried the same password twice. I’d also like to leave the passwords out of the bug report. If I go through the file with a search and replace and put a row of asterisks in place of each password I’ll have defeated the purpose of sending you the log.

What I want in this instance is to be able to recognise the first password on its second appearance. I wrote Redakt, a little command line program in Rust, to do the editing locally. I give it UTF-8 on stdin and get a copy back on stdout. The detectors come with the executable. I use it on prompts as well as logs.

## Try it

After you [install redakt](#install-the-cli), run this example in a shell on Linux or macOS.

```sh
printf '%s\n' 'Sarah called this morning.' 'Email: sarah@example.test' \
	'Password: demo-password' 'Password: another-example' \
	'Password: demo-password' | redakt --irreversible
```

Redakt replaces the name, email address, and passwords with numbered labels.

```text
[NAME_1] called this morning.
Email: [EMAIL_1]
Password: [SECRET_1]
Password: [SECRET_2]
Password: [SECRET_1]
```

The first and last passwords are both `[SECRET_1]`, so you can tell they match. Numbering starts over on each run. `[SECRET_1]` in another file can stand for a different password.

`--irreversible` saves no recovery files. Review redacted text before you share it. Redakt can miss private data or mask ordinary words.

## Install the CLI

The install scripts download a prebuilt archive and verify its SHA-256 checksum.

To install by hand, download the archive for your platform and `SHA256SUMS`. Verify the archive, extract it, and put the executable on your `PATH`. See [GitHub Releases](https://github.com/thoriqakbar0/redakt/releases) and the [release guide](docs/releasing.md#build-the-archives).

### Linux and macOS

Run the installer on glibc-based Linux or macOS with an x86-64 or ARM64 processor.

```sh
curl -fsSL https://redakt.ta-0.com/install.sh -o install.sh && sh install.sh
```

The installer uses `~/.local/bin` by default. To install elsewhere, run `REDAKT_INSTALL_DIR=/path/to/bin sh install.sh`. Add the install directory to your `PATH` if needed, then run `redakt --version`.

### Windows

On x86-64 Windows, download [install.ps1](install.ps1) and run it from its folder in 64-bit Windows PowerShell.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

The installer uses `%LOCALAPPDATA%\redakt\bin` by default. To install elsewhere, pass `-InstallDir`. Add the install directory to your user `Path`. Open a new terminal and run `redakt --version`.

### Install with Cargo

Use [Rust and Cargo](https://rustup.rs/) to install redakt from crates.io.

```sh
cargo install redakt --locked
```

To install from a local checkout, run `cargo install --path . --locked`.

## Redact a file for sharing

On Linux or macOS, run these commands to redact a UTF-8 file and print the path to a private copy. Replace `input.txt` with your source file.

```sh
copy=$(mktemp ./redacted.XXXXXX) &&
	redakt --irreversible < input.txt > "$copy" &&
	printf '%s\n' "$copy"
```

If you use Claude Code or Codex, paste this prompt and supply the file path.

> Run `redakt --irreversible` on the file I specify. Pass the file directly to stdin and save stdout to a new file that only my account can access. Keep the original file intact. Keep both files' contents out of chat, tool output, and external services. Report the new path, or explain the error without quoting either file.

Open the copy locally and check it for missed or unintended redactions before you share it.

## Restore private values in a reply

It would be rather nice if, on getting an answer to a letter from somebody I’ve been referring to as `[NAME_1]`, I didn’t have to go through the whole thing putting their name back in.

For this purpose I leave off `--irreversible`. I get a rather less memorable assortment of random placeholders and an encrypted file in which Redakt keeps track of who’s who. I’d use one such file for the whole of a correspondence. That way I can refer to the same person in my next letter and get the same placeholder.

```sh
redakt --recovery session.recovery < prompt.txt > masked.txt
```

Review `masked.txt` before sending it. Save the reply as `reply.txt`, then restore it locally.

```sh
redakt --reverse --recovery session.recovery < reply.txt > restored.txt
```

If you make so much as a one-character alteration to a placeholder you’ll get it back unaltered by Redakt. The same goes for one it’s never heard of.

I keep two private files for this purpose. I can’t put the names back with either of them on its own.

| File | Where I put it |
| --- | --- |
| `session.recovery` | The path I gave to `--recovery` |
| `session.recovery.code` | Beside it by default, or at `--code-file PATH` |

If I have to move them to another machine I send them separately. See [recovery file locations and restoration](docs/behavior/cli/restore.md).

### Filter model requests and replies

The place I’d look for a leak in a chat client is the second request. I can be scrupulous about taking Sarah’s name out of the first message and then send it off as part of the history the moment I’ve put it back in the reply. I have to go over the history, file contents and tool output afresh on each request. The restored reply is for local use only.

Here’s [a Python example](examples/openai_filter.py) for an OpenAI-compatible endpoint.

| Step | Behaviour |
| --- | --- |
| Read JSON from stdin | Reject unsupported request shapes before making a network request. |
| Send the request | Mask supported text fields in Chat Completions and Responses requests. |
| Write the reply to stdout | Wait for any stream to finish before restoring placeholders. |

```sh
python3 examples/openai_filter.py --recovery session.recovery \
	--url https://api.openai.com/v1/responses --model YOUR_MODEL < request.json
```

Set `OPENAI_API_KEY` if your endpoint requires it. Keep both recovery files out of requests.

## Process multiple documents

Use `--jsonl` to process multiple documents with one model load or to get match offsets. Send one JSON object per line with exactly two fields, `id` and `text`. Use IDs that are safe to share because redakt copies them to the output.

```sh
printf '%s\n' '{"id":"one","text":"SSN 123-45-6789"}' \
	'{"id":"two","text":"a@example.test"}' | redakt --jsonl
```

Redakt flushes one response per record with `id`, `redacted`, and `spans`. Span offsets count Unicode code points in the original text from zero, with an exclusive end. Numbered labels start over for each record. JSONL saves no recovery files. See [JSONL input errors and streaming behavior](docs/behavior/cli/jsonl.md).

## Update redakt

Run `redakt update --check` to look for a newer stable release for your platform.

- To update a standalone Linux or macOS binary in a writable directory, run `redakt update`. Redakt verifies the archive against GitHub's SHA-256 digest before replacing the executable.
- On Windows, use the download link from `redakt update --check` when an update is available. Replace the executable after redakt exits.
- To update a Cargo installation, run `cargo install redakt --locked`.

After a successful redaction with stderr attached to a terminal, redakt checks GitHub Releases at most once every 24 hours per local cache. The check sends no document contents. Notices go to stderr. Set `REDAKT_UPDATE_NOTIFY=0` to turn off automatic checks.

## Check detection coverage

Redakt combines rules for values such as emails, US Social Security numbers, and payment card numbers with a trained detector for personal data in English prose. The rules also look for cues such as `Password:` or `DOB:`. See the [cue-based rules and their limits](docs/contextual.md) and the [independent detection evaluation](docs/accuracy.md).

Run `redakt --help` for the available options. Use `--weights PATH` to load a version 2 native rules model with the built-in cue-based detector. Recompile version 1 weights before use. See the [native model format](docs/ternary.md#native-format).

For the implementation and measurements, see the [ternary rule model](docs/ternary.md), the [trained detector and evaluation](experiments/pii/README.md), and the [CPU and memory benchmarks](docs/fair-benchmark.md) with [follow-up timings](docs/performance.md).

## Contribute

Run `cargo test --locked` from the checkout. See the [contributor guide](CONTRIBUTING.md#run-checks) for the full local checks and the [macOS cross-compilation guide](docs/cross-compiling-macos.md) for building macOS binaries from Linux. Report vulnerabilities through the private channel in the [security policy](SECURITY.md).

## License

The code, compiled rules model, documentation, and synthetic fixtures use the [Apache 2.0 license](LICENSE). The trained detector uses annotations from NVIDIA's [Nemotron-PII dataset](https://huggingface.co/datasets/nvidia/Nemotron-PII) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [NOTICE](NOTICE) for attribution.
