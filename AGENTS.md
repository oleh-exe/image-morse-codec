# AGENTS.md

## Project Overview

Image Morse Codec is a lightweight educational PHP library that converts PNG and JPEG images into Morse code text files and reconstructs images from those files.

The primary goal is to provide a simple, understandable implementation of image encoding and decoding using native PHP functionality.

The library should remain lightweight, maintainable, and easy to understand.

## Core Requirements

- PHP 8.5 or newer.
- GD extension is the only required PHP extension.
- No unnecessary third-party dependencies.
- Follow PSR-12 coding standards.
- Prefer native PHP functionality whenever practical.
- Maintain compatibility with the existing public API.
- Prioritize readability and correctness over clever implementations.

Do not introduce additional runtime dependencies without a compelling technical reason.

## Architecture

The library provides two primary public methods:

- `toMorse()` — converts an image into Morse code.
- `fromMorse()` — reconstructs an image from Morse code.

The existing encoding architecture is based on the following process.

### Encoding

1. Read the source image.
2. Extract image metadata, including format, width, and height.
3. Read image pixels.
4. Extract the GD color index for each pixel.
5. Convert the decimal representation of each color index into Morse code.
6. Serialize the resulting data into a Morse code text representation.

### Decoding

1. Read the Morse code representation.
2. Extract image metadata.
3. Decode Morse code into decimal values.
4. Reconstruct pixel color values.
5. Restore the image using the appropriate GD functionality.
6. Produce the reconstructed image.

Preserve this architecture unless the user explicitly requests a redesign.

Do not introduce unnecessary abstraction layers or architectural patterns.

## Coding Standards

### General PHP

- Write code compatible with PHP 8.5+.
- Follow PSR-12.
- Use strict typing where appropriate.
- Declare return types and parameter types.
- Use descriptive variable and method names.
- Prefer explicit code over overly compact expressions.
- Keep methods focused on a single responsibility.
- Avoid unnecessary code duplication.
- Avoid premature optimization.
- Use appropriate visibility for class members.
- Prefer immutable values where practical.
- Handle errors explicitly.

### Documentation

- Add PHPDoc to public methods when appropriate.
- Document non-obvious behavior.
- Document exceptions when they are part of a method's contract.
- Avoid comments that simply repeat what the code already expresses.
- Keep documentation consistent with actual implementation behavior.

### Error Handling

- Handle invalid input explicitly.
- Do not silently ignore encoding or decoding failures.
- Do not return misleading results when an operation fails.
- Use appropriate exceptions for exceptional situations.
- Preserve the existing error-handling conventions unless there is a clear reason to improve them.

## Image Processing

Image processing must use the native GD extension.

Important considerations:

- Support the image formats already implemented by the library.
- Preserve image dimensions during encoding and decoding.
- Preserve pixel color information.
- Handle invalid or unsupported image formats.
- Validate image metadata before reconstructing an image.
- Consider GD resource and memory management.
- Handle malformed Morse code input.
- Avoid assumptions about image dimensions or pixel values that could cause incorrect reconstruction.

Do not change the underlying image representation without considering backward compatibility.

## Morse Code Encoding

The existing implementation converts decimal digits into Morse code.

When modifying the encoding or decoding logic:

- Keep encoding and decoding symmetrical.
- Ensure that every supported decimal digit has an unambiguous representation.
- Preserve the existing Morse code mapping.
- Ensure that separators and metadata can be parsed unambiguously.
- Validate malformed or incomplete input.
- Avoid changing the serialized format unless explicitly requested.

Any changes to the serialized representation must consider compatibility with previously generated Morse code files.

## Backward Compatibility

Backward compatibility is an important project requirement.

Before changing existing functionality:

1. Inspect the current public API.
2. Identify existing behavior that users may depend on.
3. Determine whether the proposed change introduces a breaking change.
4. Prefer an incremental and backward-compatible solution.
5. Explain unavoidable breaking changes before implementing them.

Do not rename or remove public methods, change their signatures, or alter their expected behavior without explicit authorization.

## Testing

When implementing or modifying functionality:

- Add or update tests where appropriate.
- Test successful encoding and decoding.
- Test PNG and JPEG handling.
- Test image dimensions.
- Test pixel color preservation.
- Test invalid input.
- Test malformed Morse code.
- Test unsupported image formats.
- Test relevant boundary conditions.

Prefer tests that verify observable behavior rather than internal implementation details.

Whenever possible, verify that an image encoded and subsequently decoded retains its original dimensions and pixel data.

Run the existing test suite and available quality checks after making changes.

Do not claim that tests or static analysis passed unless they were actually executed successfully.

## Repository and Dependency Management

Before introducing new files, dependencies, or architectural changes:

1. Inspect the existing repository structure.
2. Read `composer.json` and relevant configuration files.
3. Check existing implementation conventions.
4. Reuse existing functionality when appropriate.

Do not:

- Introduce frameworks.
- Add unnecessary Composer packages.
- Introduce JavaScript or Node.js dependencies.
- Add external image-processing libraries.
- Duplicate existing functionality.
- Modify unrelated project files.

The project should remain a standalone PHP library.

## Working with Existing Code

Before modifying code:

1. Read the relevant implementation.
2. Understand how it interacts with the rest of the library.
3. Identify existing behavior and dependencies.
4. Make the smallest reasonable change.
5. Review the resulting implementation for regressions.

Do not rewrite working code merely to introduce a different coding style or personal preference.

Avoid large refactoring tasks when a focused modification is sufficient.

## Git and Change Management

- Do not commit changes unless explicitly requested.
- Do not modify Git history.
- Do not discard existing user changes.
- Do not overwrite unrelated work.
- Keep modifications limited to the requested task.
- Clearly summarize modified files and implementation decisions.

## Codex Workflow

For every development task:

1. Understand the requested task and its acceptance criteria.
2. Inspect the relevant source code and repository structure.
3. Identify potential correctness and compatibility issues.
4. Propose an implementation consistent with the existing architecture.
5. Implement the smallest appropriate change.
6. Add or update tests where necessary.
7. Run relevant tests and quality checks.
8. Review the final changes for unintended modifications.
9. Report the implementation and verification results.

If requirements are ambiguous or a change could affect backward compatibility, ask for clarification before making potentially breaking modifications.

## Final Response

After completing a task, provide:

- A brief summary of the implementation.
- A list of modified and added files.
- Important technical decisions.
- Tests and quality checks performed.
- Any known limitations or unresolved issues.

Distinguish clearly between completed work, assumptions, and recommendations.

## General Principle

Image Morse Codec is intended to remain a small, educational, standalone PHP library.

Prefer simple, explicit, maintainable solutions.

Do not introduce complexity without a clear technical justification.

Preserve the existing architecture and public API unless the user explicitly requests otherwise.