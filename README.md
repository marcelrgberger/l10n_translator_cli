# l10n_translator_cli

[![pub package](https://img.shields.io/pub/v/l10n_translator_cli.svg)](https://pub.dev/packages/l10n_translator_cli)
[![Publish to pub.dev](https://github.com/marcelrgberger/l10n_translator_cli/actions/workflows/publish.yml/badge.svg)](https://github.com/marcelrgberger/l10n_translator_cli/actions/workflows/publish.yml)

A Dart command-line tool that translates Flutter ARB localization files with the OpenAI API. It reads your
template ARB, translates only the string values and writes one ARB file per target locale, ready for
`flutter gen-l10n`.

## Features

- Reads the template ARB configured in your existing `l10n.yaml`.
- Translates only string values; `@` metadata and non-string entries are copied unchanged.
- Preserves ICU placeholders such as `{count}` or `{name}` and rejects a locale if a placeholder changes.
- Keeps ellipsis characters, emoji and `\n` escape sequences.
- Writes one ARB file per target locale and sets `@@locale` accordingly.
- Dry-run mode, targeted locales via `--only`, selectable OpenAI model.

## How it works

```mermaid
flowchart TD
    A[l10n.yaml] --> B[Load config: arb-dir, template, locales]
    C[CLI options: --only, --model, --source-locale] --> D
    B --> D[Determine target locales<br/>without the source locale]
    D --> E[Read template ARB]
    E --> F[Extract translatable string values<br/>and their ICU placeholders]
    F --> G[OpenAI Chat Completions<br/>JSON mode, one request per locale]
    G --> H{Placeholders identical?}
    H -- no --> I[Report error for this locale<br/>and continue with the next one]
    H -- yes --> J[Merge translations into template structure<br/>set @@locale]
    J --> K{--dry-run?}
    K -- yes --> L[Print target path only]
    K -- no --> M[Write app_xx.arb]
```

## Requirements

- Dart SDK 3.0 or newer.
- An OpenAI API key in the environment:
    - macOS/Linux: `export OPENAI_API_KEY="sk-..."`
    - Windows (PowerShell): `$Env:OPENAI_API_KEY="sk-..."`
- A template ARB file with valid JSON.

## Installation

Install the CLI globally from [pub.dev](https://pub.dev/packages/l10n_translator_cli):

```sh
dart pub global activate l10n_translator_cli
```

This provides the `l10n_translator` command. Make sure the pub cache `bin` directory is on your `PATH`.

Alternatively, run it from a clone of this repository:

```sh
dart pub get
dart run bin/l10n_translator.dart
```

## Configuration (l10n.yaml)

The tool reuses the `l10n.yaml` of your Flutter project. Run it from the project root, because `arb-dir` is
resolved relative to the current working directory.

```yaml
arb-dir: lib/l10n                                 # Directory with ARB files
template-arb-file: app_de.arb                     # Template ARB (source language)
output-localization-file: app_localizations.dart  # Required, not modified by this tool
locales: en, fr, es                               # Target languages (comma-separated)
```

| Key | Required | Meaning |
|---|---|---|
| `arb-dir` | yes | Folder containing the ARB files. |
| `template-arb-file` | yes | Source template, e.g. `app_de.arb`. |
| `output-localization-file` | yes | Must be present; used by Flutter tooling, not written by this tool. |
| `locales` | no | Target locales as a comma-separated string. Can be replaced with `--only`. |

## Usage

```sh
l10n_translator [options]
```

| Option | Default | Description |
|---|---|---|
| `-c, --config <path>` | `l10n.yaml` | Path to the configuration file. |
| `--source-locale <code>` | `de` | Language of the template; skipped as a target. |
| `--model <name>` | `gpt-6-luna` | OpenAI model used for translation. |
| `--dry-run` | off | Translate but do not write files. |
| `--only <locale>` | – | Translate only these locales; repeatable, overrides `locales`. |

Examples:

```sh
# All locales from l10n.yaml
l10n_translator

# English and French only
l10n_translator --only en --only fr

# Translate without writing files (still makes paid API requests)
l10n_translator --dry-run

# Different config file and model
l10n_translator -c config/l10n.yaml --model gpt-6.2-sol
```

## Default model

Since version 1.2.0 the default model is `gpt-6-luna`, OpenAI's most efficient model for focused, high-volume
tasks ([model page](https://developers.openai.com/api/docs/models/gpt-6-luna)). It delivers the same translation
quality as the previous default `gpt-6.2-sol` at a much better cost ratio: list prices are 20 times lower for
both input and output tokens.

Requests use the Chat Completions JSON mode and omit `temperature`, so the model's default sampling settings
apply. Explicit `--model` overrides remain available, for example `--model gpt-6.2-sol`.

## Output

- The target file name is derived from the template, e.g. `app_de.arb` becomes `app_en.arb`, `app_fr.arb`.
  Region codes are supported (`app_en_GB.arb`).
- Existing target files are overwritten.
- `@@locale` is set to the target locale.
- If one locale fails, the error is printed and the remaining locales are still processed.

## Troubleshooting

The CLI prints its messages in German:

| Message | Cause |
|---|---|
| `Fehlende Umgebungsvariable OPENAI_API_KEY.` | Set `OPENAI_API_KEY` in your shell. |
| `l10n.yaml nicht gefunden` | Check `--config` and the working directory. |
| `Fehlender oder leerer Schlüssel "…" in l10n.yaml` | Add the named key, see [Configuration](#configuration-l10nyaml). |
| `ARB-Verzeichnis nicht gefunden` / `Template-ARB nicht gefunden` | Check `arb-dir` and `template-arb-file`. |
| `Keine Ziel-Locales definiert` | Set `locales` in `l10n.yaml` or pass `--only`. |
| `FEHLER bei xx: … OpenAI Error 4xx/5xx` | Check API key, model name, quota and rate limits. |
| `Platzhalter-Mismatch bei Schlüssel "…"` | The translation changed a placeholder; run that locale again. |

## Privacy and costs

- ARB string values are sent to the OpenAI API. Check your internal policies and remove sensitive data.
- Every run, including `--dry-run`, makes one paid API request per target locale.
- At the time of this release, `gpt-6-luna` costs $0.10 per million input tokens and $0.50 per million output
  tokens (previous default `gpt-6.2-sol`: $2 and $10). Reasoning tokens count toward billed output; check the
  current [model pricing](https://developers.openai.com/api/docs/models/gpt-6-luna) before large runs.

## Releasing

Publishing to pub.dev is automated with GitHub Actions using pub.dev automated publishing (OIDC, no stored
secrets).

```mermaid
flowchart LR
    A[Bump version in pubspec.yaml<br/>and CHANGELOG.md] --> B[Commit and push to main]
    B --> C[git tag vX.Y.Z<br/>git push origin vX.Y.Z]
    C --> D[GitHub Actions: publish.yml]
    D --> E[Validate package]
    E --> F[Publish to pub.dev]
```

```sh
git tag -a vX.Y.Z -m "Release X.Y.Z"
git push origin vX.Y.Z
```

The tag must match the version in `pubspec.yaml`.

## License

MIT, see [LICENSE](LICENSE).
