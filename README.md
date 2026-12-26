<p align="center">
  <img src="assets/logo.svg" alt="redakt logo" width="240">
</p>

# redakt

Redakt is a command-line program that replaces private values in text with labels, on your own machine.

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

With `--irreversible`, Redakt saves no recovery files, so you cannot restore the values from the output. Redakt can miss private data or redact ordinary words. Review the redacted text before you share it.

## Install the CLI

The install scripts download a prebuilt archive and verify its SHA-256 checksum.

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

### Install by hand

1. Download `SHA256SUMS` and the archive for your platform from [GitHub Releases](https://github.com/thoriqakbar0/redakt/releases).
2. Compare the archive's SHA-256 checksum with its entry in `SHA256SUMS`.
3. Extract the archive.
4. Move the executable to a directory on your `PATH`.

The [release guide](docs/releasing.md#build-the-archives) describes how the archives are built.

### Install with Cargo

Use [Rust and Cargo](https://rustup.rs/) to install redakt from crates.io.

```sh
cargo install redakt --locked
```

To install from a local checkout, run `cargo install --path . --locked`.

## Redact a file for sharing

On Linux or macOS, run these commands to redact a UTF-8 file. Replace `input.txt` with the path to your file. The commands save the result in a new file that only your account can read, then print its path.

```sh
copy=$(mktemp ./redacted.XXXXXX) &&
	redakt --irreversible < input.txt > "$copy" &&
	printf '%s\n' "$copy"
```

If you use Claude Code or Codex, paste this prompt and supply the file path.

> Run `redakt --irreversible` on the file I specify. Pass the file directly to stdin and save stdout to a new file that only my account can access. Keep the original file intact. Keep both files' contents out of chat, tool output, and external services. Report the new path, or explain the error without quoting either file.

Before you share the copy, open it on your machine. Check for private data that Redakt missed and for ordinary words that it redacted.

## Restore private values in a reply

If you need the private values back in a reply, leave out `--irreversible`. Redakt then replaces each value with a random placeholder and saves the original values in an encrypted recovery file.

1. Redact the prompt.

	```sh
	redakt --recovery session.recovery < prompt.txt > masked.txt
	```

2. Review `masked.txt` for private data that Redakt missed.
3. Send `masked.txt`, then save the reply as `reply.txt`.
4. Restore the private values on your machine.

	```sh
	redakt --reverse --recovery session.recovery < reply.txt > restored.txt
	```

Use the same recovery file for a whole conversation. Redakt then gives a repeated value the same placeholder in every message. Redakt restores only exact placeholders from that recovery file. It leaves an altered or unknown placeholder as it is.

You need both of these files to restore the values. Keep both private.

| File | Location |
| --- | --- |
| `session.recovery` | The path that you pass to `--recovery` |
| `session.recovery.code` | Next to `session.recovery`, or the path that you pass to `--code-file` |

If you move the files to another machine, send them separately. See [recovery file locations and restoration](docs/behavior/cli/restore.md).

### Filter model requests and replies

A chat client can leak a private value in its second request. After you restore a reply, the conversation history contains the original values again. Redact the history, file contents, and tool output before every request. Keep the restored reply on your machine.

The [Python example](examples/openai_filter.py) does this for one text request to an OpenAI-compatible endpoint.

1. It reads a JSON request from stdin. If it does not support the request's structure, it exits before it contacts the endpoint.
2. It redacts the supported text fields in a Chat Completions or Responses request, then sends the request.
3. It waits for the full reply, including a streamed reply. It then restores the placeholders and writes the reply to stdout.

If your endpoint requires an API key, set `OPENAI_API_KEY` before you run the example.

```sh
python3 examples/openai_filter.py --recovery session.recovery \
	--url https://api.openai.com/v1/responses --model YOUR_MODEL < request.json
```

Never include either recovery file in a request.

## Process multiple documents

Use `--jsonl` to redact many documents without a model load for each one, or to get the position of each match. Send one JSON object per line with exactly two fields, `id` and `text`. Redakt copies each `id` to the output, so do not put private data in it.

```sh
printf '%s\n' '{"id":"one","text":"SSN 123-45-6789"}' \
	'{"id":"two","text":"a@example.test"}' | redakt --jsonl
```

Redakt writes one JSON response per record with `id`, `redacted`, and `spans`. Each span gives the `start` and `end` of a match in the original text. Offsets count Unicode code points from zero, and `end` is the position after the last character. Numbered labels start over for each record. `--jsonl` saves no recovery files. See [JSONL input errors and streaming behavior](docs/behavior/cli/jsonl.md).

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
