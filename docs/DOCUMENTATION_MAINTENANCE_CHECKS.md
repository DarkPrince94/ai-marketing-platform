# Documentation Maintenance Checks

**Status:** Proposed maintenance task; no checker script has been written or run.
**Scope:** Repository documentation only. This is not application code.

## Purpose

Reduce avoidable maintenance work and catch simple documentation errors before a review ZIP is handed to Claude.

## Checks to automate

1. **Duplicate stable IDs:** scan decision IDs, acceptance-criterion IDs, threat IDs and Good Practice IDs within their relevant registers.
2. **Broken internal file references:** find Markdown links and inline repository paths that point to files that do not exist.
3. **Heading/list numbering:** detect duplicate or skipped numbering where the structure is machine-checkable; report ambiguous cases for human review.
4. **Required review inventory:** compare the documents named by the Claude brief and START_HERE with the files present in the repository.
5. **Review snapshot inventory:** emit a plain-text list of paths and file hashes for a specific review snapshot so Claude's uploaded ZIP can be checked against the intended source.

## Safety rules

- The checker reports problems; it does not silently rewrite documents or renumber IDs.
- It must distinguish a genuinely broken link from a reference to a future/deferred file that is intentionally not present.
- It must not scan or print secrets, credentials or private client records.
- It should use the Python standard library where practical and require no paid service or network access.
- Its own tests should include sample documents with duplicate IDs, broken links, valid anchors and intentional deferred references.
- A clean checker run is evidence of these narrow structural checks only. It does not prove the design is correct, complete, secure or implementation-ready.

## Completion criteria

- The script's purpose, supported patterns and known limitations are documented.
- Automated tests cover each supported check and known false-positive case.
- A run against the repository reports findings with file and line references.
- Any exceptions are explicit and reviewed; no automatic document changes occur.
- The checker is added to the documented review/handover process.

Do not implement this script until the founder authorises the appropriate development/maintenance work. It is not a prerequisite for the current design correction, but should be completed before repeated large documentation cycles make manual checks costly.
