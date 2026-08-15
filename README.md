# Dungeons — code sample (Unity action-RPG, unfinished)

The C# source from **Dungeons**, an unfinished Unity 2022 LTS action-RPG. This repository is a
**code sample**, not the full project: it contains only my own scripts (~220 files). The Unity
Asset Store dependencies it was built on — art, editor tooling, behavior-tree AI, DI framework —
are omitted for licensing reasons, so the code **does not compile or run standalone**. It's shared
to show how I structure a non-trivial Unity codebase.

## Architecture

Split into separate assemblies (`*.asmdef`) so dependency direction is enforced by the compiler —
gameplay depends on abstractions, not the other way round.

- **`Runtime/Abstractions`** — interfaces, models, and service contracts; the rest of the code is
  written against these, not against concretions.
- **`Runtime/Game`** — gameplay implementations: components, controllers, services, spells, and
  behavior-tree tasks.
- **`Runtime/DI`** — dependency-injection wiring (installers and factories).
- **`Editor`** — editor-side tooling.

## Dependencies (referenced, not included)

Built against Zenject (dependency injection), Odin Inspector, Behavior Designer, and Unity HDRP.
The `using` statements for these remain in the source; the packages themselves are not
redistributed here.

## Status

Unfinished / paused — shared as a portfolio code sample.

## License

[MIT](LICENSE) © Oliver Vea.
