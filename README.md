# RobRun Settings Editor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-9333ea?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0369a1?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-db2777?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0284c7?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**RobRun Settings Editor** is a lightweight, cross‑platform desktop application designed to simplify the creation, modification, and validation of configuration files for the **RobRun** automation suite. The tool provides an intuitive graphical interface that abstracts the underlying JSON/YAML syntax, enabling both novice users and seasoned developers to manage complex settings without manual editing errors.

---

## Overview

RobRun is a powerful, extensible automation framework used for orchestrating repetitive tasks across Windows, macOS, and Linux environments. While the core engine is highly flexible, it relies heavily on a set of structured configuration files that dictate the behavior of jobs, schedules, resource pools, and integration points. Historically, users have edited these files directly in a text editor, which can be error‑prone, especially when dealing with nested objects, arrays, and conditional parameters.

The **RobRun Settings Editor** addresses this pain point by providing a dedicated environment where configuration elements are presented as logical groups, each accompanied by contextual help, validation rules, and real‑time previews. The editor reads existing configuration files, renders them in a user‑friendly layout, and writes them back in a clean, consistently formatted style. It also includes utilities for importing/exporting settings, version comparison, and schema‑based validation against the official RobRun schema.

Key goals of the project are:

* **Reliability** – Prevent malformed configurations from reaching the runtime engine.
* **Usability** – Reduce the learning curve for new users while still offering advanced options for power users.
* **Extensibility** – Allow developers to plug in custom validation rules or UI extensions without modifying the core codebase.

The repository contains the full source code, build scripts, unit tests, and documentation needed to compile and extend the editor on any supported platform.

---

## Key Features

- **Cross‑Platform UI** – Built with Electron and React, the editor runs natively on Windows 10+, macOS 10.15+, and major Linux distributions.
- **Schema‑Driven Validation** – Automatically validates configurations against the official RobRun JSON schema (v2.3) and displays inline error messages.
- **Live Preview Pane** – Shows a formatted, syntax‑highlighted view of the underlying file as you edit, updating in real time.
- **Section‑Based Navigation** – Tree view on the left lets you jump to any configuration block (e.g., *Jobs*, *Resources*, *Triggers*, *Logging*).
- **Contextual Help** – Hover over any field to see a tooltip with a description, accepted values, and example usage.
- **Import / Export** – Load existing `.json` or `.yaml` files, or export the current configuration to either format with a single click.
- **Version Diff** – Compare two configuration files side‑by‑side, with colour‑coded additions, deletions, and modifications.
- **Undo / Redo Stack** – Unlimited undo/redo history for safe experimentation.
- **Theme Support** – Light and dark themes, with the ability to add custom CSS themes.
- **Extensible Plugin System** – Write plugins in JavaScript/TypeScript to add new validation rules, UI widgets, or integration points (e.g., pulling secrets from a vault).
- **Automated Unit & Integration Tests** – 100 % test coverage for core logic, ensuring reliability across releases.

---

## Configuration

The editor works with the same configuration structure that the RobRun engine expects. Below is a high‑level outline of the most common top‑level sections. The UI mirrors this hierarchy, allowing you to expand each node and edit its properties.

### 1. `global`

Contains global settings that affect the entire runtime environment.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `runMode` | `"production"` \| `"development"` | `"production"` | Determines logging verbosity and error handling behaviour. |
| `maxConcurrentJobs` | integer (1‑∞) | 5 | Upper limit for simultaneously executing jobs. |
| `logDirectory` | string (path) | `./logs` | Directory where log files are written. |
| `enableMetrics` | boolean | `false` | When `true`, metrics are exposed on a Prometheus endpoint. |

### 2. `jobs`

An array of job definitions. Each job can contain nested steps, environment variables, and schedule information.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | string (UUID) | ✅ | Unique identifier for the job. |
| `name` | string | ✅ | Human‑readable name displayed in UI dashboards. |
| `enabled` | boolean | ✅ | If `false`, the job is ignored by the scheduler. |
| `schedule` | object | optional | Cron‑style schedule definition (see `schedule.cron`). |
| `steps` | array of objects | ✅ | Ordered list of actions to execute. |
| `environment` | object | optional | Key‑value map of environment variables for the job. |

### 3. `resources`

Defines reusable resources such as connection strings, API keys, and file paths.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"database"` \| `"api"` \| `"file"` | ✅ | Category of the resource. |
| `name` | string | ✅ | Unique name used by jobs to reference the resource. |
| `config` | object | ✅ | Provider‑specific configuration (e.g., `host`, `port`, `credentials`). |
| `secure` | boolean | optional | If `true`, the value will be masked in UI and logs. |

### 4. `triggers`

Event‑driven mechanisms that can start jobs outside of a cron schedule.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"webhook"` \| `"filewatch"` \| `"messageQueue"` | ✅ | Kind of external event. |
| `targetJobId` | string (UUID) | ✅ | Identifier of the job to launch. |
| `condition` | object | optional | Optional filter that must evaluate to `true` before triggering. |

### 5. `logging`

Fine‑grained control over log output.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `level` | `"debug"` \| `"info"` \| `"warn"` \| `"error"` | `"info"` | Minimum severity to record. |
| `format` | `"json"` \| `"text"` | `"json"` | Log serialization format. |
| `rotation` | object | optional | Settings for file rotation (size, count, time). |

### 6. `extensions`

List of enabled plugins and their configuration.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `pluginId` | string | ✅ | Identifier of the plugin (must match a folder in `plugins/`). |
| `config` | object | optional | Arbitrary JSON passed to the plugin at initialization. |

> **Note:** The editor automatically loads the official schema (`robrun-schema.json`) from the `schemas/` directory. When you open a configuration file, the editor validates each field against this schema and highlights any mismatches. You can also switch between JSON and YAML representations via the **File → Export As** menu.

---
