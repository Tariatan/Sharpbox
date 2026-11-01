---
name: csharp-conventions
description: Personal C#/.NET conventions — coding guidelines (correctness, architecture, design complexity, file organization), naming, patterns/idioms, and testing. Use when writing or reviewing C# code.
---

# C# Conventions

Personal C#/.NET conventions layered on top of whatever the repo's own guidelines say. These rules take precedence over general style preferences but never override repository-specific guidance.

Detail lives in the reference files below; read whichever ones are relevant to the task at hand.

- `references/coding-guidelines.md` — file/type organization, the correctness/architecture/design-complexity checklist, and general things to avoid.
- `references/naming.md` — naming conventions for fields, properties, methods, constants, enums.
- `references/patterns.md` — layout/readability, language idioms, modern framework features, null handling, async/concurrency, disposal.
- `references/testing.md` — unit test conventions.
- `references/logging.md` — logging conventions (coherent story, log levels, start/end patterns, event/request logging, separators).
- `references/ui-numeric-input.md` — read when implementing or reviewing numeric-only WPF or Avalonia fields: reject invalid typing and paste before insertion, preserve selection behavior, and test actual input events.
