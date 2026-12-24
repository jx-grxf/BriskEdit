# Contributing to BriskEdit

Thanks for helping improve BriskEdit. This project is a native macOS developer tool, so changes should preserve local-first behavior, low resource use, and a small trusted surface area.

## Good First Contributions

- Syntax-highlighting rules for additional languages (Tree-sitter grammars).
- Run-button toolchain entries for languages not yet supported.
- Accessibility, keyboard, and VoiceOver polish.
- Unit tests for `TextDocument`, `WorkspaceModel`, and `RunService` resolution.
- Documentation fixes that make installation or preview status clearer.

## Development Setup

```bash
brew install xcodegen
./script/build_and_run.sh              # generate the project, build, launch
./script/build_and_run.sh build-only   # build without launching
xcodebuild test -project BriskEdit.xcodeproj -scheme BriskEdit -destination 'platform=macOS' \
  -onlyUsePackageVersionsFromResolvedFile -skipPackageUpdates
```

Building requires Xcode 26 or newer; the app itself runs on macOS 15 and later. The `project.yml` is the source of truth; the generated `.xcodeproj` is ignored. After touching `project.yml` or adding files, regenerate it with `./script/prepare_xcode_project.sh`, which also installs the committed SwiftPM lock.

## Pull Request Guidelines

- Open pull requests against `dev`. `main` only takes release pull requests from `dev` and `hotfix/*` branches; see [`docs/release.md`](docs/release.md).
- Keep PRs focused on one behavior or documentation area.
- Explain the user-facing impact and the validation you ran.
- Add or update tests when changing document, workspace, or run-resolution behavior.
- No telemetry, network upload, account requirement, or backend dependency without a dedicated design discussion first.
- No third-party SwiftPM dependency added without a one-line justification of what it replaces (a hand-written 50-line file is almost always better than a new package).
- Match the existing code style: `@Observable` over `ObservableObject`, `@MainActor` on UI types, no `Combine` in the editor pipeline.

## Release Changes

Release-facing changes should update `RELEASE_NOTES.md` or `docs/release.md` when they affect download, packaging, signing, installer behavior, or public trust.

