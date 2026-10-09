# &nabla; chronomancy.io

**Coleman Dimensional Encoding** is a framework for making data answer questions faster by encoding records into the right dimensions.

Information that looks missing from one perspective is already there, encoded in a dimension that the perspective doesn't include. Add the right dimensions to a dataset and every query follows a geodesic, the shortest possible path through the structure to the answer.

Three concepts define the framework:

- **WASP** (Workload Aware Sufficient Placement). Every true answer is found, every false positive is filtered, work scales with the answer rather than the dataset, and no dimension is wasted.
- **CDE** (Coleman Dimensional Encoding). Analyze the workload, encode each record as a coordinate, build the index, translate queries into bounded probes.
- **MSS** (Minimally Sufficient Specification). Every claim is classified as a definition, guarantee, assumption, or unknown. Nothing is stated without knowing which category it belongs to.

## Repositories

| Repository | Description |
|---|---|
| [chronoforth](https://github.com/chronomancy-io/chronoforth) | Minimal subroutine threaded Forth for the Commodore 64. Tail call elimination and open coded hot primitives, with verified cycle counts. |
| [chronosat](https://github.com/chronomancy-io/chronosat) | A SAT verifier on an unmodified Commodore 64. A native 6502 kernel checks 2048 variables across 1024 clauses in 183K cycles, about 13x the plain Forth version. |
| [chrono6502](https://github.com/chronomancy-io/chrono6502) | Headless, exact MOS 6502 and 6510 core in Rust. Boots the real ChronoForth kernel and runs the full Forth 2012 suite in about 0.45 seconds. |
| [chronosynthea](https://github.com/chronomancy-io/chronosynthea) | Synthetic patient generator in Rust, sampling a fingerprint calibrated to Java Synthea's marginal rates. Millions a second on the stats path, about 88 to 92K a second to Parquet. |
| [chronohipaa](https://github.com/chronomancy-io/chronohipaa) | A Python reference encoder mapping each health record to a fixed 20 byte (154 bit) CDE vector. Lossy by design, not a certified deidentification product. |
| [chronoscribe](https://github.com/chronomancy-io/chronoscribe) | A seven stage Python pipeline that cleans Internet Archive hOCR scans into Markdown via a deterministic O(1) decision table. Linear in token count. |
| [chronocom](https://github.com/chronomancy-io/chronocom) | A combat and tactical AI overhaul for XCOM 2: War of the Chosen. Transparent hit chances; per turn AI work bounded by a fixed grid, independent of unit count. |
| [chronoquit](https://github.com/chronomancy-io/chronoquit) | A macOS menu bar utility that encodes each app as a seven dimensional state vector and quits idle low priority apps once they cross a threshold. |
| [chronoboiler](https://github.com/chronomancy-io/chronoboiler) | Zero dependency bash scaffolding and shared templates that give the chrono repositories one consistent, validated structure. |

## Site

[chronomancy.io](https://chronomancy.io). Formal definitions, history, and full documentation.
