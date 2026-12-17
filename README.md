# deribit-trading

Deribit Trading Bot is an open-source project for deribit trading bot. It provides CLI tooling, API
integration and offline-safe execution.

Operators working in this niche often need repeatable local execution without relying on ad hoc
scripts. This release packages the workflow in a single CLI executable with local configuration, API
integration support and offline-safe execution paths.

## Download

- [Windows](../../releases/latest/download/deribit-trading-win-x64.zip) (zip)
- [macOS](../../releases/latest/download/deribit-trading-macos-universal.zip) (zip)
- [Linux](../../releases/latest/download/deribit-trading-linux-x86_64.tar.gz) (tar.gz)

Each archive contains the `deribit-trading` executable and its runtime files for the selected platform. Unpack
it into a working directory and keep the binary on `PATH`. See
[docs/quickstart.md](docs/quickstart.md) for a short walkthrough of the first run.

## Configuration

Copy [config.example.yaml](config.example.yaml) and adjust the fields for your environment:

```yaml
mode: run
input: ./data/input.json
output: ./out/result.json
endpoint: 127.0.0.1:8080
api_key_env: API_KEY
timeout_seconds: 30
retries: 2
offline: false
```

- `mode` selects the workflow executed by the CLI.
- Input and output paths are resolved relative to the working directory.
- Timeout, retry and offline fields control execution safety.
- Keep credentials in environment variables rather than committing them to configuration files.

## Usage

<img src="docs/images/deribit-trading-windows-82382a.jpg" width="750" alt="deribit-trading Windows">

<details><summary>Additional view</summary>

<img src="docs/images/deribit-trading-linux-38ff09.jpg" width="580" alt="deribit-trading Linux">

<img src="docs/images/deribit-trading-macos-a34a74.png" width="570" alt="deribit-trading macOS">

</details>

The executable runs locally, reads options from configuration files and returns structured output
for scripts and terminal review. Run `deribit-trading --help` for the complete option list. A typical flow validates
the configuration, executes the task and inspects the written report:

```bash
deribit-trading --config config.yaml validate
deribit-trading --config config.yaml run
```

The screenshots above show the same workflow on Windows, Linux and macOS. See
[docs/quickstart.md](docs/quickstart.md) for a shorter walkthrough.

## Output

![deribit-trading verification output](docs/images/deribit-trading-view1-18e7f0.webp)

The command prints a concise run summary, including the selected mode, input source and output path.
Structured results are written to the configured output file so later steps can parse them without
scraping terminal text. Inspect the report and exit status before starting a longer unattended run.

## Limitations

- Requires local configuration and input files prepared by the operator.
- Command flags and output fields follow the bundled help reference.
- API-backed features depend on reachable endpoints and valid credentials.
- Review outputs before consuming files in downstream scripts.
- Distributed under the MIT license; see [LICENSE](LICENSE).
