# Build and test

How to build and test this repo. The kocsiscs-skills skills (`bug-hunting`, `bug-fixing`) read this file before they run anything.

## Branches

- **Main branch**: `<main>`. Hunt from `origin/<main>` and branch fixes from it, never from a local feature branch.

## Files

- **Source files**: `<e.g. '*.cs' '*.razor'>`
- **Test files** (left out of a hunt's file list): `<e.g. '^test/'>`
- **Generated files** (never hunted or hand-edited): <paths, or "none">

## Build

```bash
<the build command; the fastest form that still catches errors>
```

<How long it takes, and which warnings are known and can be ignored.>

## Test

```bash
<the test command; how to run only the tests near a change>
```

## Line endings

<e.g. "CRLF, core.autocrlf=true: plain git add". Or what to check when a diff shows a whole file changed.>
