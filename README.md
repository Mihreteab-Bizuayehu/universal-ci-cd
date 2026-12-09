# Universal CI/CD

A reusable, cache-enabled multi-language GitHub Actions composite action supporting **Node.js**, **Python**, **Java**, **C# / .NET**, **Go**, and **PHP**.

Designed for single repositories and monorepos, with automatic language and package-manager detection, lockfile-aware dependency caching, toolchain-native default linters, and command overrides.

## Supported Languages & Tooling

| Language | Auto-Detection Markers | Package / Build Tool | Default Lint | Default Test | Default Build |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Node.js** | `package.json` | `npm`, `pnpm`, `yarn` | `lint` script (`--if-present`) | `<pkg-manager> test` | `build` script (`--if-present`) |
| **Python** | `manage.py`, `requirements.txt`, `pyproject.toml` | `pip` | `ruff` / `flake8` / `compileall` | `pytest` / `unittest` | `python -m compileall -q .` |
| **Java** | `pom.xml`, `build.gradle`, `build.gradle.kts` | `maven`, `gradle` | `validate` / `check -x test` | `test` | `package -DskipTests` / `assemble` |
| **.NET** | `*.sln`, `*.slnx`, `*.csproj` | `nuget` (`dotnet`) | `dotnet format --verify-no-changes` | `dotnet test --no-restore -c Release` | `dotnet publish --no-restore -c Release` |
| **Go** | `go.mod` | `gomod` (`go`) | `gofmt` check + `go vet ./...` | `go test -race ./...` | `go build ./...` |
| **PHP** | `composer.json` | `composer` | `composer validate --strict`, Pint / PHPCS | Pest / PHPUnit | `composer validate --no-check-publish` |

## Quick Start

### Basic Usage (Auto-Detect)

```yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run Universal CI/CD
        uses: Mihreteab-Bizuayehu/universal-ci-cd@main
        with:
          run-lint: "true"
          run-tests: "true"
          run-build: "true"