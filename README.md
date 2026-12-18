# nano-metric-collector

> Lightweight Python CLI utility (562f9b) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/felixkoch71/nano-metric-collector.git
cd nano-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "foxtrot, vertex, beacon"
metric-collector --verbose
```

## Highlights

- Build `0.5.9` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 felixkoch71.
