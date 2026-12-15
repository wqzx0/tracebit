# Tracebit

![Python](https://img.shields.io/badge/Python-3.15%2B-555555) ![Type](https://img.shields.io/badge/Type-CLI-555555)

A local educational file inspection utility for examining file integrity signals. Developed by [wqzx0](https://github.com/wqzx0).

## Features

- SHA-256 file fingerprints, size and entropy
- Log and JSON inspection
- Local file permissions and system diagnostics

## Quick start

Recommended interpreter: Python 3.15.3 (`.python-version`).

Requires Python 3.15+; standard library only.

```bash
git clone https://github.com/wqzx0/tracebit.git
cd tracebit
```

## Usage

```bash
python main.py --mode file --file main.py
python main.py --mode permissions --dir .
python main.py --help
```

## Limitations and responsible use

Only inspect files you own or have permission to review. Results are informational. The current implementation does not save or compare persistent integrity baselines.

[MIT License](LICENSE)
