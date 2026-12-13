# MassEffect‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0d9488?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-4f46e5?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-ea580c?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0f766e?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

> A comprehensive, community‑driven toolkit that streamlines the process of creating, sharing, and managing cheat scripts for the Mass Effect series.
> The project is built with a focus on clarity, safety, and extensibility, allowing developers, modders, and enthusiasts to experiment with game mechanics while respecting the integrity of the original titles.

---

## Table of Contents

1. [Why MassEffect‑Cheats?](#why-masseffect‑cheats)
2. [Getting Started](#getting-started)
3. [Installation](#installation)
4. [Core Concepts](#core-concepts)
5. [Usage Examples](#usage-examples)
6. [Command‑Line Interface](#command-line-interface)
7. [Configuration & Options](#configuration--options)
8. [Compatibility Matrix](#compatibility-matrix)
9. [Extending the Tool](#extending-the-tool)
10. [Contributing Guidelines](#contributing-guidelines)
11. [Code of Conduct](#code-of-conduct)
12. [License & Legal Notice](#license--legal-notice)

---

## Why MassEffect‑Cheats?

Mass Effect is renowned for its branching narratives, deep character development, and complex combat mechanics. For many players, the desire to experiment with new strategies or to test balance changes has led to a vibrant modding community. However, the lack of a unified framework for creating and distributing cheat scripts has fragmented efforts and created confusion around safety and compatibility.

MassEffect‑Cheats was conceived to:

- **Unify** the process of scripting in‑game variables, player stats, and environmental states.
- **Ensure safety** by sandboxing scripts and providing rigorous validation.
- **Promote transparency** through a clear documentation workflow and versioned releases.
- **Encourage collaboration** by offering a plugin architecture and a public registry of scripts.

---

## Getting Started

Below is a quick walk‑through that will have you running your first script in less than five minutes.

1. **Prerequisites** – Install the required runtime and dependencies.
2. **Clone the repository** – Get the source code locally.
3. **Create a virtual environment** – Keep your global Python environment clean.
4. **Install the package** – Use `pip` to add MassEffect‑Cheats to your environment.
5. **Run a sample script** – Verify the installation works.
6. **Explore the CLI** – Learn the available commands and options.

> **Tip:** If you prefer Docker, a pre‑built image is available in the `docker` folder. This eliminates the need for a local Python installation.

---

## Installation

### 1. Prerequisites

| Component | Minimum Version | Notes |
|-----------|-----------------|-------|
| Python | 3.11+ | The package uses type hints and the `asyncio` module. |
| pip | 21+ | Standard Python package installer. |
| git | 2.30+ | For cloning the repository. |

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/MassEffect-Cheats.git
cd MassEffect-Cheats
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate # On Windows use `.venv\Scripts\activate`
```

### 4. Install the Package

```bash
pip install -e .
```

> The `-e` flag installs the package in editable mode, making it easier to test changes locally.

### 5. Verify the Installation

Run the following command to ensure the CLI is available:

```bash
mecheats --help
```

You should see a help message listing the available sub‑commands.

---

## Core Concepts

MassEffect‑Cheats revolves around three foundational abstractions:

| Abstraction | Purpose | Example |
|-------------|---------|---------|
| **Script** | A declarative file that describes desired state changes (e.g., “set player health to 999”). | `health_boost.yaml` |
| **Engine** | The runtime that interprets scripts, validates them, and applies changes to the game via the official SDK or a sandboxed API. | `mecheats-engine` |
| **Registry** | A central repository of scripts that users can browse, rate, and download. | `https://registry.masseffectcheats.com` |

These abstractions allow users to:

- Write scripts in a human‑readable format (YAML/JSON).
- Validate scripts against a schema before execution.
- Share scripts with the community through the registry.
- Extend the engine with new capabilities via plugins.

---

## Usage Examples

Below are several real‑world scenarios that illustrate how MassEffect‑Cheats can be applied.

### 1. Basic Variable Manipulation

Create a file called `full_credits.yaml`:

```yaml
# full_credits.yaml
variables:
 - name: "player_credits"
    value: 999999
```

Run the script:

```bash
mecheats apply full_credits.yaml
```

The CLI will validate the schema and apply the change to the running game.

### 2. Conditional Logic

```yaml
# conditional_boost.yaml
variables:
 - name: "player_health"
    value: 1000
    condition: "player_level >= 20"
```

Only players at level 20 or higher will receive the health boost.

### 3. Batch Operations

```yaml
# batch_update.yaml
batch:
 - name: "Set all weapons to max damage"
    operations:
      - set:
          target: "weapon"
          field: "damage"
          value: 999
 - name: "Increase all armor values"
    operations:
      - set:
          target: "armor"
          field: "defense"
          value: 50
```

Execute with:

```bash
mecheats batch batch_update.yaml
```

### 4. Using Plugins

Suppose you have a plugin that introduces a new “magic” variable. Install it:

```bash
pip install mecheats-plugin-magic
```

Now your script can reference `magic_level`:

```yaml
variables:
 - name: "magic_level"
    value: 10
```

The engine will automatically load the plugin and handle the variable.

---

## Command‑Line Interface

The `mecheats` executable exposes a rich set of sub‑commands. Below is a brief overview.

| Command | Description | Example |
|---------|-------------|---------|
| `apply` | Apply a single script to the game. | `mecheats apply full_credits.yaml` |
| `batch` | Execute a series of operations defined in a batch script. | `mecheats batch batch_update.yaml` |
| `validate` | Validate a script against the schema without applying changes. | `mecheats validate full_credits.yaml` |
| `registry` | Interact with the public registry: `list`, `download`, `upload`. | `mecheats registry list` |
| `config` | View or modify global configuration. | `mecheats config set log_level=DEBUG` |
| `plugin` | List, install, or remove plugins. | `mecheats plugin list` |

Run any command with `--help` for detailed usage:

```bash
mecheats apply --help
```

---

## Configuration & Options

MassEffect‑Cheats reads configuration from two sources:

1. **Environment Variables** – `MECHEATS_` prefixed variables override defaults.
2. **Configuration File** – Located at `$HOME/.mecheats/config.yaml`.

Below is the default configuration schema:

```yaml
# config.yaml
logging:
 level: "INFO"
 file: "~/mecheats.log"

engine:
 timeout_seconds: 30
 sandbox: true
 sandbox_path: "~/mecheats_sandbox"

registry:
 url: "https://registry.masseffectcheats.com"
 api_key: null

plugins:
 enabled:
    - "mecheats-plugin-magic"
    - "mecheats-plugin-skilltree"
```

### Common Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--verbose` / `-v` | flag | `false` | Enables verbose output. |
| `--config` | path | `~/.mecheats/config.yaml` | Override the configuration file. |
| `--dry-run` | flag | `false` | Validate without applying changes. |
| `--log-file` | path | `~/mecheats.log` | Specify custom log location. |
| `--api-key` | string | `None` | Provide an API key for the registry. |

---

## Compatibility Matrix

| Feature | Mass Effect 1 | Mass Effect 2 | Mass Effect: Andromeda |
|---------|---------------|---------------|------------------------|
| Variable Manipulation | ✔ | ✔ | ✔ |
| Conditional Logic | ✔ | ✔ | ✔ |
| Batch Operations | ✔ | ✔ | ✔ |
| Plugin System | ✔ | ✔ | ✔ |
| Remote Registry | ✔ | ✔ | ✔ |
| Sandbox Execution | ✔ | ✔ | ✔ |
| API Version 1.0 | ✔ | ✔ | ✔ |
| API Version 2.0 | ✖ | ✔ | ✔ |

> **Note:** Support for older game patches is maintained on the `legacy` branch. Refer to the branch documentation for detailed instructions.

---

## Extending the Tool

MassEffect‑Cheats is intentionally modular. Developers can add new capabilities by creating a plugin that follows the `mecheats.plugin` interface.

### 1. Create a New Plugin

```bash
pip install setuptools
python setup.py develop
```

Your plugin must expose a `register(engine)` function that receives the engine instance. Inside this function you can add new variable types, validation hooks, or custom commands.

### 2. Register the Plugin

Add the plugin name to the `plugins.enabled` list in your configuration file. The engine will automatically import it.

### 3. Publish a Plugin

If you wish to share your plugin, publish it to PyPI and add the package name to the `plugin-index.md` in the `docs` folder. The registry will automatically detect and list it.

---
