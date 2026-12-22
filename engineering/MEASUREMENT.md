# Engineering measurement - 22 December 2026

The published figure is **134,149 unique nonblank physical source lines across
845 unique selected source files**. It includes comments/docstrings and inline
source, implementation, test/validation harnesses and development tools.

## Selection

The measurement covers selected RPCA/Transponder backend and processing code,
the identified neural engine static import closure, Quantum Core/RQH, CA/PKI
engineering and selected internal tools and prototypes. The full website,
historical archives, creative assets, model weights and remote-only applications
were not counted. It is not the complete RajISG codebase or a deployed-only census.

The selected files were read locally on 22 December 2026. No product code or tests
were executed to produce these figures. File-level counts and hashes and the
counting script are retained privately; no source listings or file paths are
published with these aggregate statistics.

## Counting and exclusions

- Count physical lines with at least one non-whitespace character.
- Exclude known vendor/dependency directories, build outputs, runtime/customer
  data, credentials, documentation, binary assets, archives, test vector payloads,
  minified files and detected generated files.
- Normalize line endings and deduplicate identical source content using SHA-256;
  15 repeated copies were excluded. Different versions and near-duplicates may remain.
- Classify implementation, test/validation and engineering tools by paths and
  filenames. This is not runtime coverage analysis.

All selected files were readable. Category, language and project subtotals were
checked against the total. The figure is a dated snapshot and must be remeasured
before it is represented as a later current total.

## What it establishes

Engineering volume in the selected source set. It does not establish original
authorship of every line, exhaustive licensing, passing tests, production
readiness, comparative product quality or independent security assurance.
Known third-party exclusions are a bounded source selection, not a full legal
or per-line ownership review. Shared files are counted once.
