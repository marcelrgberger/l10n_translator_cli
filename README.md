# L10n Translator (CLI)

A small Dart command-line tool that generates translations for ARB files (Flutter/Intl) via OpenAI and saves them as
separate ARB files per target language.

## Features

- Reads a template ARB from a configured directory.
- Translates only the actual string values (no `@` metadata).
- Preserves ICU placeholders like `{count}`, `{name}`, `{total}` exactly.
- Writes a separate ARB file per target locale.
- Optional dry run, targeted locale selection, selectable OpenAI model.

## Prerequisites

- Dart SDK 3.0 or newer.
- OpenAI API key as environment variable:
    - macOS/Linux: `export OPENAI_API_KEY="sk-..."`
    - Windows (PowerShell): `$Env:OPENAI_API_KEY="sk-..."`
- ARB template file with valid JSON.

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

Create an `l10n.yaml` in the project, for example:

```yaml
arb-dir: lib/l10n                                 # Directory with ARB files
template-arb-file: app_de.arb                     # Template ARB (source language)
output-localization-file: app_localizations.dart  # Not modified by this tool
locales: en, fr, es                               # Target languages (comma-separated)
```

- `arb-dir`: Folder containing the ARB files.
- `template-arb-file`: The source template (e.g. `app_de.arb`).
- `output-localization-file`: Not written by this tool, but commonly used by Flutter tooling.
- `locales`: List of target locales as a comma-separated string. Can be overridden via CLI.

## ARB Requirements

- Translatable entries are plain string values. ARB metadata such as keys starting with `@` are not
  translated.
- Placeholders in ICU format (e.g. `{name}`, `{count}`) must be correctly present in the template and are carried over
  as-is.
- Emojis, ellipsis characters (...) and line breaks (`\n`) are preserved.

## Usage

General:

- `l10n_translator [options]`

Options:

- `-c, --config <path>`: Path to `l10n.yaml` (default: `l10n.yaml`)
- `--source-locale <code>`: Source language of the template (default: `de`)
- `--model <name>`: OpenAI model (default: `gpt-6-luna`)
- `--dry-run`: Write nothing, only display
- `--only <locale>`: Translate only these target locales; can be specified multiple times (overrides `locales` from
  `l10n.yaml`)

Examples:

- Standard run with `l10n.yaml`:
    - `l10n_translator`
- English and French only:
    - `l10n_translator --only en --only fr`
- Dry run (shows what would be written):
    - `l10n_translator --dry-run`
- Different config file and model:
    - `l10n_translator -c config/l10n.yaml --model gpt-6.2-sol`

## Default model

Since version 1.2.0 the default model is `gpt-6-luna`, OpenAI's most efficient model for focused, high-volume
tasks ([model page](https://developers.openai.com/api/docs/models/gpt-6-luna)). In the maintainer's use it delivers
the same translation quality as the previous default `gpt-6.2-sol` at a much better cost ratio: list prices are
20 times lower for both input and output tokens.

The Chat Completions JSON response format is retained. Requests omit `temperature`, so the model's default
sampling settings apply. Explicit `--model` overrides remain available, for example `--model gpt-6.2-sol`.

## Output

- For each target locale, a corresponding target name is derived from the template file name, e.g.:
    - Template `app_de.arb` -> Target `app_en.arb`, `app_fr.arb`, ...
- The `@@locale` field is set to the target locale in the result.
- With `--dry-run`, no files are written.

## Troubleshooting

- "Missing environment variable OPENAI_API_KEY.": Set the API key in your shell environment.
- "l10n.yaml not found" or "ARB directory not found": Check paths in `--config` and `l10n.yaml`.
- HTTP errors from OpenAI (4xx/5xx): Check API key, model name, quota/rate limits, network.
- "Placeholder mismatch": Ensure that placeholders in all strings are correct and are not
  altered in the translation.

## Notes on Privacy and Costs

- Contents of ARB strings are sent to the OpenAI API. Check internal policies and remove sensitive data.
- Costs may apply depending on the model and data volume.
- `--dry-run` still sends translation requests to the API and incurs usage charges;
  it only prevents writing the resulting files.
- At the time of this release, `gpt-6-luna` costs $0.10 per million input tokens and $0.50 per million output
  tokens (previous default `gpt-6.2-sol`: $2 and $10). Reasoning tokens count toward billed output; check the
  current [model pricing](https://developers.openai.com/api/docs/models/gpt-6-luna) before large runs.

## Releasing

Publishing to pub.dev is automated with GitHub Actions (`.github/workflows/publish.yml`) using pub.dev
automated publishing (OIDC, no stored secrets):

1. Bump `version` in `pubspec.yaml` and add an entry to `CHANGELOG.md`.
2. Commit and push to `main`.
3. Tag and push: `git tag -a vX.Y.Z -m "Release X.Y.Z" && git push origin vX.Y.Z`

The tag must match the version in `pubspec.yaml`.

## License

MIT
