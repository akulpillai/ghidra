# Ghidra fork — standing instructions

This is a fork of Ghidra (`akulpillai/ghidra`) modified in support of the **PCodeBCSD** research project
at `/evaldisk/akul/pcode/PCodeBCSD`. Changes here exist to fix things that degrade cross-architecture
binary code similarity detection.

## 1. Commit granularity

**Fine-grained and modular. One logical change per commit.**

A reader must be able to understand a change by reading **one commit, two or three at the absolute
most**. Someone reviewing "what did U1 do?" should read a single diff and be done.

- No mixing unrelated spec edits in one commit.
- No drive-by reformatting, whitespace fixes, or renames alongside a functional change.
- No "and also" commits. If the message needs an "and also", it is two commits.
- The diff is the explanation. Write the message so the *why* is clear, since the *what* is already
  visible.

## 2. Frugality

Write the minimum. This is someone else's codebase.

- Prefer the smallest edit that expresses the change.
- Match the surrounding style exactly — indentation, comment convention, naming.
- Do not restructure, modernise, or "improve" code you are only passing through.
- Do not add abstraction for a second case that does not exist yet.

## 3. Scope discipline — verify before editing

Ghidra's specs are full of near-identical names. Confirm the exact set of sites before changing any.

Worked example from U1: grepping `VectorFloatToSigned` in `ARMneon.sinc` matches 52 lines, but the four
userops actually needing change have **3 call sites each, 12 in total**. The remaining 40 belong to
`VectorFloatToSignedFixed`, `VectorFloatToUnsignedFixed`, `VectorFloatToSignedRound` and
`VectorFloatToUnsignedRound` — fixed-point and explicit-rounding variants with **different semantics**
that must not be touched. Always word-boundary match (`\bName\(`) and count per name before editing.

## 4. Documentation lives in PCodeBCSD, not here

**Every change in this fork must have a corresponding entry in
`/evaldisk/akul/pcode/PCodeBCSD/docs/GHIDRA-CHANGES.md`**, because that file is what the paper draws on.
Each entry records:

- the measurement that motivated the change
- exact files and line numbers
- the commit SHA in this fork
- measured before/after on the project's corpora
- **the fidelity cost** — what semantic information the change discards

A fork commit without a `GHIDRA-CHANGES.md` entry is incomplete. Do not write project narrative,
results tables, or rationale into files in this repo; keep this repo's history clean and specific.

## 5. Upstreamability

Shape every change as something Ghidra could plausibly accept.

- Follow existing conventions in the file being edited. For example, the ARM spec's own style for
  replacing a userop with a native op is to keep the original commented alongside:
  `Sd = trunc(Sm16);#VectorFloatToSigned(Sm16,roundMode);` (`ARMneon.sinc:1878`). Match that.
- No project-specific naming, no references to PCodeBCSD, in code or comments here.
- Prefer completing something upstream evidently started over inventing a new mechanism.
- Note in the commit message when a change is a candidate for an upstream PR.

## 6. Environment

- **This fork is the runtime.** Build it and run from `build/dist/`. Never mix a spec compiled here with
  a release package from elsewhere — a 12.2 spec under a 12.1 runtime makes every measurement ambiguous.
- Build: `./gradlew assembleAll` (not `buildGhidra`, which deletes the uncompressed dist). Needs JDK 25
  and this repo's `./gradlew`; the system gradle is too old.
- `dependencies/` is symlinked to the read-only reference clone at `/evaldisk/akul/pcode/ghidra` to avoid
  a second 1.2 GB fetch.
- **Shared server.** `nice` long builds and cap workers (`--max-workers=6`). Do not fan out across all
  cores.
- After a spec-only change, recompile just the affected language with `support/sleigh` rather than
  rebuilding everything.

## 7. Provenance

Forked from upstream at `a14dad67f3` (`Ghidra_12.1.2_build-1040-ga14dad67f3`, version 12.2 DEV).

The project's read-only reference clone is at `/evaldisk/akul/pcode/ghidra`, pinned at `30d4a5a70d`
(build-1025). All `file:line` citations in the PCodeBCSD docs were verified to hold at **both** commits,
so the 15-commit drift does not invalidate them. Re-verify if that clone or this fork moves.
