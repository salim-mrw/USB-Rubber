
# AGENTS.md

## Project Overview

USB-Rubber is an Arduino C++ library that provides a small API for sending keyboard input to a computer over native USB HID.

Repository: https://github.com/salim-mrw/USB-Rubber

## Read Before Making Changes

1. Read `README.md` for documented installation, supported boards, key names, and public methods.
2. Inspect the implementation under `src/` before changing behavior.
3. Inspect `library.properties` for Arduino Library Manager metadata.
4. Review existing examples under `examples/` before changing or adding examples.
5. Treat source code as the authority for implementation details. Do not invent undocumented APIs.

## Compatibility Constraints

The README documents support for:

- Arduino Leonardo
- Arduino Micro
- Arduino Nano based on ATmega32u4

The library requires native USB support and an ATmega32u4-based board. Do not broaden compatibility claims without testing and updating documentation.

## Coding and Change Guidelines

- Keep the public API small and consistent with the existing `usbrubber` class.
- Follow the coding conventions already present in the source files.
- Avoid unrelated refactoring.
- Keep changes compatible with the Arduino build environment and the library's existing dependencies.
- Do not add dependencies unless necessary and documented.
- Preserve the existing license and attribution.
- Update `README.md` and relevant examples whenever public behavior, supported keys, installation, or compatibility changes.
- Do not document a method, constant, or feature unless it exists in the source and has been verified.

## Examples and Testing

- Keep examples minimal and focused on demonstrating documented library behavior.
- Verify compilation for documented ATmega32u4-based boards when an Arduino toolchain is available.
- If hardware testing was not performed, state that clearly. Never imply that it was.
- Review generated keyboard input carefully so tests do not send unintended input to an active computer session.

## Responsible Use

This library can generate keyboard input on a connected host.

- Use and test it only on systems you own or are explicitly authorized to operate.
- Keep examples transparent and non-destructive.
- Do not add functionality intended to access accounts, collect credentials, evade security controls, or execute actions without the host user's knowledge.

## Documentation Quality

- Use clear English in repository-facing documentation.
- Prefer precise terms such as `USB HID`, `keyboard input`, `Arduino`, and `ATmega32u4`.
- Keep claims factual and traceable to source code or verified tests.
- When uncertain, ask for clarification rather than guessing.
