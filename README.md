# NEAT: A Benchmark for Indirect Control Flow Recovery

This repository contains **SUNBench25**, a micro-benchmark suite for evaluating
how well binary analysis tools recover indirect control flow (function
pointers, callbacks, virtual dispatch, exceptions, anonymous functions, and
switch/jump tables), together with the push-button analysis framework used to
evaluate tools against it.

It accompanies the paper *NEAT: A Benchmark for Indirect Control Flow Recovery*
(Static Analysis Symposium, SAS 2026), a collaboration between the Auburn
University Program Understanding Laboratory and Sandia National Laboratories,
developed under the Software Understanding for National Security (SUNS) program.

## Layout

```
benchmark/   SUNBench25 suite: 100 x86-64 binaries (ELF + PE) grouped by construct,
             each colocated with its CFR ground-truth file.
source/      Per-binary source code and debug info. This is METADATA to help
             interpret failures but it is NOT part of the benchmark and new binaries should not be 
             produced from this source code. Recompiling the source will not reproduce the shipped 
             binaries and will invalidate the ground truth.
analysis/    The evaluation framework: per-tool Docker containers under tools/,
             the driver (analyze), CFR/ground-truth validators, and result
             display helpers.
```

## The CFR file format

Each benchmark question lives in a JSON "CFR" file colocated with its binary.
Four fields are required:

- `program` — path to the binary, relative to the CFR file.
- `question` — currently: *"What are the file offsets for the instructions that
  are the targets of the `<instruction>` instruction at file offset `<offset>`?"*
- `groundtruth` — the correct answer as a list of file-offset strings.
- `evaluation` — currently only `"set"` (compared as set equality).

Optional fields (`source`, `compiler`, `flags`, …) are allowed and encouraged.
Answers use **file offsets**, not virtual addresses, so they are independent of
any tool's loader/relocation scheme. A fully worked example (source -> compiled
indirect jump -> CFR file -> tool output -> evaluation) is in Appendix A of the
accompanying paper.

## Running the evaluation

Tools run in Docker containers so results reflect out-of-the-box, push-button
behavior. From `analysis/`:

1. Build the tool containers: `build_all_the_tools` (or
   `build_all_the_tools_with_a_proxy` behind a proxy). Each subdirectory of
   `tools/` is one tool and carries a `questions.json` describing which questions
   it can answer and the script used to answer them.
2. Run the driver (`analyze`) over a directory of CFR files. For each CFR it
   selects a tool-specific `-<tool>-cfrs.json` script if present, otherwise a
   generic script, normalizes the tool's virtual-address output back to file
   offsets, and compares against ground truth by set equality.

Outputs are classified as **Correct / Over / Under / Other / Empty** (see the
paper, Section 4.3).

> Note: `tools/` includes more tools than the five reported in the paper
> (angr, Ghidra, IDA Pro, Rose, SJA). The extras are additional integrations and
> are not part of the reported evaluation.

## Ground truth

Ground truth was derived by two independent methods that had to agree before an
entry was accepted: (1) manual derivation, independently confirmed by two
contributors, and (2) automatic derivation via the analysis framework.
Correctness was further validated dynamically (GDB on Linux, WinDBG on Windows)
by exercising `argc` over 1–300 and recording observed targets at each indirect
site.

## License

See [`LICENSE`](LICENSE). Portions of this work were authored at Sandia National
Laboratories (NTESS / U.S. DOE-NNSA, contract DE-NA0003525); the applicable
license and copyright notice are as stated in `LICENSE`.
