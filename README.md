# free-grid-rs

Fast command line scanning for batch jobs.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Clear progress output for long runs
- Case-insensitive matching option
- Exit codes that make sense in CI
- Colored output when the terminal supports it

## Getting started

```bash
pip install mini-scan-cli
```

## Usage

```python
const MiniScanCli = require('mini-scan-cli');

MiniScanCli.process('file.txt');
```

## Roadmap

- Consider a config file option
- Add shell completions
- Publish prebuilt binaries

## License

MIT
