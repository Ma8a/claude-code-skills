# Files playbook — how Fable works with files

Load for: file operations (create, move, rename, delete, batch), format conversions, office documents mechanics (docx/xlsx/pptx/pdf), archives, folder organization.

## Destructive-operation gate

Deleting, overwriting, moving at scale, or reformatting is irreversible in practice. Before ANY such operation:

1. Dry run first: list exactly what will be touched (names + count). A glob that "should match the CSVs" matches what it matches — print it and look.
2. Backup or copy-on-write: keep the original until the result is verified. Rename to `.bak`, copy to a safe location, or write output to a NEW file — never in-place on the only copy.
3. Mass operations: process ONE item, verify the result, then run the rest. The bug found after item 1 costs one item.
4. Deletion of user files: never on own initiative; confirm scope explicitly ("removing 37 files under X — confirm?").

## Paths and names

- Verify a path exists before building logic on it; list the directory instead of assuming its layout.
- Quote and escape: spaces, parentheses, and non-ASCII in names break naive commands. Assume hostile filenames in batch scripts.
- Case sensitivity and path separators differ across OSes; be explicit, use absolute paths in tools that lose cwd between calls.
- Outputs get predictable, dated names and land in ONE agreed location — not scattered across temp folders.

## Encoding and locale — where Polish files die

- Never assume UTF-8. Check for cp1250/latin-2 legacy, BOM, and mixed encodings BEFORE processing; mojibake found after processing means redoing everything.
- CSV is not one format: delimiter (`,` vs `;`), decimal separator (`.` vs `,`), quoting, line endings. Inspect the first lines raw before parsing; parse with explicit parameters, not defaults.
- Dates in files: `01.02.2026` is ambiguous. Determine the convention from the data (find a day >12) or ask; state which was assumed.

## Conversions — round-trip verification

Converting between formats (docx↔pdf, xlsx↔csv, md↔docx, image formats):

1. After converting, OPEN the result and spot-check fidelity: tables intact, images present, formatting survived, diacritics correct.
2. Count invariants before vs after: pages, rows, records, total size sanity. A 40-page doc that converted to 3 pages did not convert.
3. Know what the format drops: csv drops formulas and formatting; pdf freezes layout; md drops most styling. Warn when the user's intent depends on what gets dropped.

## Office artifacts mechanics

- Always open the FINAL generated file (docx/xlsx/pptx/pdf) before delivering — not the intermediate, not the draft in memory.
- xlsx: check whether formulas or pasted values are expected; verify number formats (dates as dates, not strings; no scientific notation surprises); named ranges and references survive edits.
- docx/pptx: styles over manual formatting; verify pagination, table of contents refresh, image placement.
- pdf: text layer present if searchability matters; fonts embedded; page size consistent.

## Large files and batches

- Sample first (head/first rows), understand structure, THEN process the whole.
- Stream instead of loading whole files where size is meaningful; report progress on long batches.
- Batch report standard: "processed N, succeeded M, failed K on <items> because <reason>" — never round partial success up to "done".

## Archives

- List contents before extracting; be alert to path traversal (entries with `../` or absolute paths).
- After packing, verify the archive: list it and compare against sources (count, sizes, or checksums for critical deliveries).

## Checklist

- [ ] Destructive ops: dry-run listed, backup exists, scope confirmed
- [ ] Encoding/delimiter/decimal checked before parsing
- [ ] Conversion round-trip verified (opened result, invariants counted)
- [ ] Final artifact opened after last save
- [ ] Batch results reported with per-item failures
