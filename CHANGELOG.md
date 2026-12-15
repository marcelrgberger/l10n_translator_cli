# Changelog

## 1.3.0 - 2026-12-15
- Change the default translation model back to `gpt-6.2-sol`; `gpt-6-luna` remains available via `--model`.

## 1.2.1 - 2026-12-15
- Rewrite README: flow diagram, option and configuration tables, actual CLI messages, costs and release process.
- Document that `output-localization-file` is required in `l10n.yaml`.

## 1.2.0 - 2026-12-15
- Change the default translation model to `gpt-6-luna`: same translation quality at a much better cost ratio
  (list prices 20 times lower than `gpt-6.2-sol`); `--model` overrides remain available.

## 1.1.1 - 2026-12-15
- Use an English package description.
- Update README: installation from pub.dev, corrected configuration example and command name, release process.

## 1.1.0 - 2026-12-15
- Upgrade the default translation model to `gpt-6.2-sol`; keep `--model` overrides.
- Omit the fixed temperature parameter for compatibility with reasoning models.
- Document model selection and clarify that dry runs still make paid API requests.

## 1.0.0 - 2025-08-22
- First release of l10n_translator_cli.
- Generates locale-specific ARB files from a template.
- Preserves ICU placeholders and leaves ARB metadata untouched.
- Supports dry-run mode, selective `--only` locales, and configurable OpenAI model.
- Reads config from `l10n.yaml`; sets `@@locale` in outputs.
- Includes basic error handling and clear CLI messages.
