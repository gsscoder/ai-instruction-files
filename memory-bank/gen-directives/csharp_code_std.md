# C# Code Standards (Backend)

- Generate code targeting .NET 10 using only C# 14 language features, favoring modern and expressive syntax over legacy patterns
- Prefer explicit typed parameters over `params object[]`/`dynamic`; use only for argument forwarding and document consumed keys
- Do not use shared mutable instances as default initializers; initialize mutable state in constructor or method
- Do not mutate caller-owned reference types unless explicitly documented; otherwise return new instances
- Throw specific exceptions for errors; avoid sentinel returns (`null`/`false`/`-1`) unless required by spec
- Use `var` only when type is obvious; use explicit types in signatures, fields, and non-obvious expressions