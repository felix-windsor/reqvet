# reqvet

A fast, zero-dependency requirements.txt auditor and linter designed to enforce clean, deterministic dependency trees in local development and CI/CD pipelines.

## Features
- Detects unpinned dependencies (`--require-pinned`)
- Flags conflicting duplicate specifications
- Warns on insecure `http://` package sources
- Warns on loose open-ended `>=` ranges without upper bounds
- Structured `--json` reporting for CI automation
- Zero third-party dependencies (Python 3.10+ standard library only)

## Installation

    pip install git+https://github.com/hopi-2/reqvet.git

## Usage

    # Basic audit
    reqvet requirements.txt

    # Enforce strict pinning and output JSON for CI
    reqvet requirements.txt --require-pinned --json

## Run Tests

    python -m unittest discover -s tests -v

## License
MIT
