# HF PoCTest

> [!WARNING]
> **Educational and authorized security-testing use only.**
>
> This repository is a small proof-of-concept for studying Hugging Face CLI extension packaging and execution behavior. It does not grant permission to test, access, modify, or execute code on any system you do not own or are not explicitly authorized to assess.
>
> Use it only in a local, isolated environment or in a properly authorized lab. The author provides this project without a guarantee of legal compliance or safety and is not responsible for misuse, unauthorized use, damage, or violations of applicable laws or platform policies.

HF PoCTest demonstrates how a Python package can be installed and registered as an extension for the Hugging Face CLI.

## Purpose

This project is intended for:

- learning how Hugging Face CLI extensions are structured;
- studying package-based CLI command registration;
- demonstrating extension installation in a controlled environment;
- training, research, and reproducible security exercises;
- experimenting with defensive detection and analysis.

It is **not** designed or intended for unauthorized testing or real-world payload delivery.

## Requirements

- A supported operating system: macOS, Linux, or Windows
- Python with a version supported by the installed Hugging Face CLI
- The official Hugging Face CLI
- Explicit authorization for every environment where the extension is executed

## Installation

The Hugging Face CLI is required to install and run CLI extensions.

### macOS and Linux

```bash
curl -LsSf https://hf.co/cli/install.sh | bash -s -- --exclude-skill
hf extensions install s0ld13rr/hf-poctest
```

### Windows (PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -c "& ([scriptblock]::Create((irm https://hf.co/cli/install.ps1))) -ExcludeSkill"
hf extensions install s0ld13rr/hf-poctest
```

## Usage

Run the extension from a terminal:

```bash
hf poctest
```

The current implementation prints a simple demonstration message and an educational-use reminder:

```text
Hello from hf-poctest extension!
USE FOR EDUCATIONAL PURPOSES ONLY
```

## Project structure

```text
hf-poctest/
├── pyproject.toml
└── src/
    └── hf_poctest/
        ├── __init__.py
        └── cli.py
```

The main entry point is [`src/hf_poctest/cli.py`](src/hf_poctest/cli.py). It is registered by the `hf-poctest` console script in [`pyproject.toml`](pyproject.toml).

## Safety and responsible use

Before installing or running this project:

1. Verify that you have written authorization to perform the test.
2. Use disposable, isolated, and non-production systems.
3. Do not connect it to credentials, secrets, production services, or sensitive data.
4. Do not use or distribute it outside an explicitly approved lab or exercise.
5. Follow your organization’s policies and the applicable laws of your jurisdiction.

A README disclaimer does not itself establish authorization or remove legal responsibility. Do not assume that an educational label makes a particular use permissible.

## Development

To experiment locally, clone the repository and install it in an isolated environment:

```bash
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows
.venv\Scripts\Activate.ps1

python -m pip install -e .
hf poctest
```

Keep experiments limited to local samples and approved test systems.

## References

- [Hugging Face CLI guide](https://huggingface.co/docs/huggingface_hub/main/en/guides/cli)
- [Hugging Face CLI extensions](https://huggingface.co/docs/huggingface_hub/main/en/guides/cli-extensions)
