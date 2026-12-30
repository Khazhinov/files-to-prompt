# Changelog

[Русский](CHANGELOG.ru.md)

## 0.6.2 - 2026-12-30

- Validate inputs before opening the output. Reject explicit input aliases and skip the output and its links during directory traversal. Require Click 8 or newer for resource cleanup.

## 0.6.1 - 2026-12-01

- Read UTF-8 files and Git ignore rules consistently on Windows.
- Check binary-file warnings on stderr with current and older Click versions.
- Publish fork releases on GitHub. The inherited PyPI deploy job runs only in the upstream repository.
