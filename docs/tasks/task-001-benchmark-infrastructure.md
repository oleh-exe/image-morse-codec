# Task #1 — Benchmark Infrastructure

## Goal

Introduce an isolated and reusable benchmarking environment for Image Morse Codec.

The purpose of this task is to establish a consistent way to measure and compare different encoding, decoding, and serialization approaches.

The benchmark infrastructure must remain separate from the main library implementation.

This task focuses exclusively on building the benchmarking foundation. It does not involve optimizing or replacing the existing encoding and decoding algorithms.

---

## 1. Benchmark Directory Structure

Create a dedicated `benchmarks/` directory.

Proposed structure:

```text
benchmarks/
├── fixtures/
│   └── ...
├── algorithms/
│   ├── encoding/
│   └── decoding/
├── scripts/
│   ├── run-encoding.php
│   ├── run-decoding.php
│   └── run-round-trip.php
└── results/
    └── .gitkeep
```

Adjust the structure where necessary to maintain simplicity and consistency with the existing repository.

Responsibilities:

- `fixtures/` — consistent input images and test data.
- `algorithms/` — experimental algorithm implementations.
- `scripts/` — reusable benchmark execution scripts.
- `results/` — generated benchmark results.

Do not introduce unnecessary abstractions or dependencies.

---

## 2. Consistent Test Fixtures

Prepare a reusable set of test images.

The fixtures should cover different image dimensions and characteristics.

Include, where practical:

- Very small images.
- Small images.
- Medium-sized images.
- Large images.
- Images with different color distributions.
- Images with transparency.
- Images with repeated pixel values.
- Images with varied pixel values.

All algorithms must operate on identical input data when their results are compared.

Avoid generating different input data for individual algorithm implementations.

If fixtures are generated programmatically, ensure that their generation is deterministic.

---

## 3. Experimental Algorithm Contracts

Define simple and consistent contracts for experimental encoding and decoding implementations.

The contracts should allow different algorithms to be executed by the same benchmark infrastructure.

For example:

```php
interface EncoderInterface
{
    public function encode(array $pixelIndexes): string;
}
```

```php
interface DecoderInterface
{
    public function decode(string $encodedData): array;
}
```

These interfaces are intended exclusively for the experimental benchmarking environment.

Do not introduce them into the main library API unless there is a clear architectural reason.

The infrastructure must support multiple independent algorithm implementations.

Do not assume that every encoder uses the same serialization format.

Each decoder must be compatible with the corresponding encoded representation.

---

## 4. Encoding Benchmarks

Implement a reusable mechanism for measuring encoding performance.

Measure:

- Execution time.
- Peak memory consumption.
- Encoded output size.

Use `hrtime(true)` for execution time measurements.

Use `memory_get_peak_usage(true)` for peak memory measurements.

Ensure that memory measurements are isolated between benchmark runs.

Prefer executing individual benchmark measurements in separate PHP processes to avoid interference from previous runs.

The benchmark must use identical input data for all compared algorithms.

---

## 5. Decoding Benchmarks

Implement a reusable mechanism for measuring decoding performance.

Measure:

- Execution time.
- Peak memory consumption.
- Decoded output size in terms of the resulting data structure where relevant.

Each decoder must receive the appropriate encoded input.

When comparing multiple decoding implementations, ensure that they receive equivalent input data representing the same original pixel information.

Do not compare incompatible serialization formats as if they were interchangeable.

---

## 6. Round-Trip Benchmarks

Implement a benchmark for complete encoding and decoding operations.

Measure:

- Total execution time.
- Encoding time.
- Decoding time.
- Peak memory consumption.
- Encoded output size.

Validate that the decoded pixel data matches the original input.

A benchmark implementation must not be considered successful if it produces incorrect decoded data, regardless of its performance.

Keep correctness validation separate from performance measurements where practical.

---

## 7. Benchmark Result Collection

Store benchmark results in a structured format.

JSON is preferred for the initial implementation.

Each result should include, where applicable:

- Algorithm name.
- Algorithm version or identifier.
- Operation type.
- Input fixture identifier.
- Input dimensions.
- Execution time.
- Peak memory consumption.
- Output size.
- Correctness status.
- PHP version.
- GD version.
- Execution environment information where practical.

Use consistent units:

- Execution time: milliseconds.
- Memory consumption: bytes.
- File size: bytes.

Ensure that benchmark results can be compared across different algorithm implementations.

Do not overwrite previous results unintentionally.

---

## 8. Reproducibility

Implement benchmark execution rules that help produce consistent measurements.

Requirements:

- Use the same fixtures across comparable experiments.
- Keep the execution environment consistent.
- Support multiple measurement repetitions.
- Record individual measurements.
- Calculate and report the median execution time.
- Avoid including fixture generation or unrelated setup operations in measured execution time.
- Record relevant PHP and GD environment information.

Do not introduce complicated statistical analysis.

The initial implementation should remain lightweight.

---

## 9. CLI Execution

Provide simple CLI entry points for running benchmarks.

The infrastructure should support:

- Running encoding benchmarks.
- Running decoding benchmarks.
- Running round-trip benchmarks.

Allow selecting the algorithm and fixture where practical.

Keep command-line usage straightforward.

Document the available commands and their arguments.

---

## 10. Scope and Restrictions

This task is strictly limited to benchmarking infrastructure.

Do not:

- Optimize the existing `ImageMorseCodec` implementation.
- Change the existing public API.
- Replace the current Morse serialization format.
- Introduce alternative production algorithms.
- Refactor the main library unnecessarily.
- Add external dependencies without a compelling reason.
- Introduce complex benchmarking frameworks.
- Mix experimental code with the main library implementation.

Preserve PHP 8.5+ compatibility.

Require only native PHP functionality and the existing GD extension.

Follow PSR-12 coding standards.

Prefer readable and maintainable implementations over clever abstractions.

---

## 11. Documentation

Add documentation describing:

- The purpose of the benchmark infrastructure.
- Directory structure.
- How to add a new experimental algorithm.
- How to add a new fixture.
- How to execute benchmarks.
- How results are collected and stored.
- How to interpret benchmark metrics.
- Limitations of benchmark measurements.

Make all CLI examples directly executable.

---

## 12. Acceptance Criteria

The task is considered complete when:

- [ ] A dedicated benchmark environment exists.
- [ ] Test fixtures are available and reproducible.
- [ ] Experimental encoder and decoder contracts are defined.
- [ ] Multiple algorithm implementations can be registered or selected without modifying benchmark execution logic.
- [ ] Encoding benchmarks work.
- [ ] Decoding benchmarks work.
- [ ] Round-trip benchmarks work.
- [ ] Execution time is measured using `hrtime(true)`.
- [ ] Peak memory consumption is measured.
- [ ] Encoded output size is measured.
- [ ] Multiple measurement repetitions are supported.
- [ ] Median execution time is calculated.
- [ ] Decoded data correctness is validated.
- [ ] Results are stored in a structured format.
- [ ] Benchmark execution is documented.
- [ ] The main library implementation and public API remain unchanged.
- [ ] Existing tests and quality checks continue to pass.

---

## Final Notes

The benchmark infrastructure is intended to support future experiments involving different Morse encoding, decoding, and serialization strategies.

It must make adding and comparing experimental algorithms straightforward.

The main library should remain lightweight and independent of the benchmarking environment.

**Prioritize reproducibility, correctness, simplicity, and maintainability over benchmark infrastructure complexity.**