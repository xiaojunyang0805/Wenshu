# Plan: moving the WordCraft pin past the DOCX move (#778)

Status: plan, not started (2026-12-06).

## Where things stand

- Pin `05f781cf` (2026-11-09). WordCraft main `508e22d6` is 2278 commits ahead.
- WordCraft #778 (2026-11-14) moved the DOCX reader and writer (and RTF) to
  `storytold/craft-libs`: `craft-docx` reads and writes OOXML into `craft-wordmodel`, and
  `crates/docx/src/model_bridge.rs` maps that model to WordCraft's document. Main takes craft-libs
  as git dependencies at one rev (`0a15c60d` now) in the workspace `Cargo.toml`.
- 18 of the 104 queue patches touch `crates/docx`, 8 of them only `crates/docx`:

| Patch | DOCX part |
|---|---|
| 0003 | `w:hint` read and write (`props.rs`) |
| 0005, 0009, 0024, 0031 | `characterSpacingControl`, `balanceSingleByteDoubleByteWidth`, grid settings (`meta.rs`, `write/settings.rs`) |
| 0016, 0026 | Normal style id clash; defaults when there is no styles part |
| 0034 | break inside `w:t` |
| 0035, 0039 | VML text box with empty imagedata; WordArt fill opacity |
| 0036 | `w:spacing` in lines (`props.rs`) |
| 0051 | hanging indent from `leftChars` (test only) |
| 0055 | `distT=4294967295` |
| 0066 | backport of #6453 picture fills (drop: upstream has it) |
| 0067, 0069 | keep `app.xml` Application; WPS files lay out as mode 14 |
| 0068 | `m:nor` math runs keep `w:eastAsia` |
| 0094 | `rFonts` with only `hAnsi` |

## Approach

1. **craft-libs joins the queue** like winit: `upstream.lock` gets a `craft-libs` line at the rev
   WordCraft's new pin uses, `scripts/sync-upstream.sh` checks it out to `upstream/craft-libs` and
   applies `patches/craft-libs/*.patch`, and a queue patch to WordCraft's `Cargo.toml` points the
   craft-libs crates at that path (`[patch."https://github.com/storytold/craft-libs"]`).
2. **Split each of the 18 patches** into a craft-libs part (reading and writing in `craft-docx`,
   fields in `craft-wordmodel`) and a WordCraft part (the bridge plus `doc`/`layout`). Drop 0066.
   Keep the patch numbers and add a suffix (`0005a` WordCraft, `patches/craft-libs/0005-…`) so
   F-numbers and PROGRESS references still point somewhere.
3. **Choose a new pin**: a main commit with green CI, after #5002–#5006 if they merge first
   (fewer patches to carry).
4. **Re-fit the other 86 patches** to the new pin, layout and fonts first (most of them).
   Expect conflicts in `para/lines.rs`, `para/grid.rs`, `table.rs`, `fallback.rs`. The 2026-11-09
   bump re-fitted 65 patches over a smaller distance.
5. **Gates and checks**: Windows and Linux gates (expect upstream layout changes to move scores
   both ways; trace every document that loses a matching page count), J4 PDF, J5 round-trip,
   OFD check, web build (`cargo xtask wasm` equivalent), desktop smoke. Update baselines only after
   the drops are explained.
6. **Upstream**: the craft-libs halves of #5005 (`w:hint`) and #5006
   (`characterSpacingControl`), and #5327/#5463, become craft-libs PRs from the split patches.
   Opening them needs the user's go-ahead (new repo).

## Risks

- Memory: building WordCraft plus craft-libs from path needs `CARGO_BUILD_JOBS=2` (1 under WSL
  with the gate running) and `RUST_MIN_STACK=67108864`.
- `craft-wordmodel` may not have a slot for what a patch stored (for example `hint_ea`,
  `Settings::wps_layout`): those need a model field upstream first, or the bridge reads it from
  the passthrough XML.
- The web build size (wasm 34 MB) may grow with craft-libs.

## Size

Roughly: one session for the craft-libs queue plumbing and the 18 splits, one or two for
re-fitting and gates.
