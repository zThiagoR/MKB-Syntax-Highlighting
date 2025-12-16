# Changelog

All notable changes to the "MKB Syntax Highlighting" extension will be documented in this file.

## [1.0.0] - 2025-12-15

### Added
- Initial release
- Syntax highlighting for MKB language
  - Keywords and control flow statements
  - Built-in variables (%HEALTH%, %XPOS%, etc.)
  - User variables (#numeric, &string, @label)
  - Special parameters ($$!, $$?, $$[])
  - String literals with variable interpolation
  - Comments (// style)
  - Numbers with time suffixes (ms, t)
  - Operators (comparison, logical, arithmetic)
  - Minecraft color codes (&1-f, §1-f)
- **MKB Dark color theme** with Minecraft-inspired colors
  - Optimized for MKB syntax
  - Color codes displayed with their actual Minecraft colors
  - High contrast for better readability
- Code snippets for common structures
  - Control flow (if, for, foreach, do, switch)
  - Functions (function, call)
  - Common actions (echo, log, wait, set, etc.)
- Language configuration
  - Bracket matching
  - Auto-closing pairs
  - Comment toggling
  - Code folding
  - Indentation rules
