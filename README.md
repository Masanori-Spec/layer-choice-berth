# LayerChoiceBerth 1.0

[配布ZIPをダウンロード](./LayerChoiceBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Create a **new initial-view profile** for an existing layered PDF. For artwork proofs with language, colorway, revision or annotation layers, choose visible and hidden layers by PDF object identity; request exactly one option from specified sets. The tool minimizes changes to the original default visibility while honoring explicit choices, PDF radio groups and locked layers. It keeps the editable PDF layers and appends a small default-configuration revision.

**Not redaction.** The full original PDF is retained byte for byte as the prefix; hidden content and older states remain recoverable. Never use visibility settings to remove confidential information or to share a restricted version of a document.

## Run

Python 3.10+ with pypdf (tested 6.21.4). These examples are entirely synthetic.

    python -m pip install -r requirements.txt
    python layer_choice_berth.py inspect examples/case00/source.pdf
    python layer_choice_berth.py apply examples/case00/plan.json demo-output

Success creates demo-output/profile.pdf and report.json in a **new** output folder. A hold (exit 2) emits just report.json when the output folder can be created. Verify the candidate in the PDF viewer or print workflow you will actually use. Keep the source.

### Choose your profile

Place a plan beside a trusted local .pdf. The inspector prints the object-ID/name/default-visible/locked list, radio groups and a plan_template. Copy the template into your JSON, then set:

    {
      "file": "source.pdf",
      "source_sha256": "<exact value from inspect>",
      "required": {"6:0": true},
      "exactly_one": [["5:0","6:0"],["7:0","8:0"]]
    }

The value 6:0 is PDF object number 6, generation 0, even if another layer has the same display name. SHA-256 binds the plan to the exact original file. required sets explicit visibility. exactly_one says precisely one of each listed group is visible. Groups can overlap. Existing PDF RBGroups are *at most one*; locked groups must retain their original default state. Contradictions, unsupported automatic usage/state and stale source hashes hold instead of guessing.

## Computation and preservation

Interpret default BaseState ON/OFF (default ON), then ON and OFF arrays; reject inconsistent references and already-conflicting radio groups. Search Boolean visibility assignments with constraints and incremental cost bounds. Primary objective is minimum number of flips relative to the source state; tie-breaker is lexicographically smallest visibility tuple (false before true) in the source OCG order. All previous layer and alternate configuration IDs remain. Exactly-one choices are a plan constraint for the initial profile, not a new persistent radio-group policy.

pypdf creates an incremental revision. Only the existing indirect holder of the default configuration (catalog, OCProperties or D dictionary) may be rewritten; the xref stream/trailer is appended. The original bytes must remain the exact output prefix. The three eligible state fields are BaseState, ON and OFF; a canonical direct-tree comparison checks all other fields in that holder. The new state uses BaseState OFF and explicit ON and OFF ID arrays. All other object revisions are rejected. The tool never flattens or removes layers. The report gives exact original/output hashes, changed object IDs, old/new visibility and lock data.

## Existing features and difference

[Adobe PDF Reference 1.6, optional content](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.6.pdf#page=370) describes default configuration, radio groups and locked UI state. [Acrobat layer management](https://helpx.adobe.com/acrobat/desktop/edit-documents/pdf-layers/manage-layers.html) already changes layer states, and [PyMuPDF layer APIs](https://pymupdf.readthedocs.io/en/latest/classes/document/layers.html) already expose setting them. This utility adds a bounded exact profile resolver, source identity, minimum flips under overlapping requirements, and incremental preservation checks. It does not claim other applications cannot edit or automate layer visibility.

## Verification and viewer limitations

- 1,600 independent Boolean-oracle cases: 205,008 complete assignments tested; 6,390 feasible assignments, 684 accepted cases and 916 held cases; optimum and tie-breaking agreed.
- 20 synthetic layered PDFs (classic xref fixtures) accepted, seven held (automatic state, usage, Unchanged, lock, radio, impossible exactly-one and stale hash). MuPDF object inspection compared 213 original indirect-object bodies, raw page streams and alternate configurations. The original PDF remained the exact prefix, only its default holder had a new revision.
- Poppler 26.05.0 rendered all 20 profiles; each matched a separately constructed flat reference, totaling 230,400 RGB pixel positions. Source/profile images differed by 24,768 pixel positions across the 20 cases, demonstrating real visibility changes. The flat references are synthetic test artwork only, not export/redaction features.
- MuPDF 1.26.6 (PyMuPDF) exposed the expected stored layer configuration for every output, but rendered just seven of twenty profile images correctly in these tests. Condition-specific observations (source match, profile match, out of five each):
  - Unique names, no alternate config: 5, 5
  - Repeated names, no alternate config: 5, 2
  - Unique names, alternate config: 0, 0
  - Repeated names, alternate config: 0, 0
  This is a measured viewer mismatch, not a diagnosis of its internal implementation. Do not assume layer states visually match across PDF viewers. The tool preserves repeated names and alternatives by identity; for these files use a verified consumer, or reconsider your delivery format. The alternate config content was not removed to force any viewer.
- Acrobat, print devices, physical output, mobile viewers, production corpus and commercial demand are unverified. Real viewers can choose another configuration or apply print/export/user overrides. Only initial standard view states are in scope.

## Scope

Trusted unsigned local PDF 1.5–1.7 up to 16 MiB, up to 4,096 xref entries, generation-zero used objects and no compressed object streams, 1–18 OCGs, at most 32 radio groups and 24 exactly-one selections. Unsupported: encryption, forms, signature indicators, catalog name trees, catalog open actions, automatic default /AS, non-View intent, OCG Usage dictionaries, Unchanged base state, inconsistent references, detected JavaScript/SetOCGState and additional actions. This is a scoped editor, **not** an exhaustive PDF security/sanitization or signature validator; do not open or edit untrusted files. User-supplied required IDs must match the inspected source, not a reused name. No general rendering/flattening or guarantee of print/export states.

Replay (the tests additionally use PyMuPDF 1.26.6, Pillow 13.0.0 and Poppler pdftoppm 26.05.0). Choose a new empty directory:

    python -B tests/test_oracle.py replay
    python -B tests/test_native.py replay

See verification/ for actual counts and preview images. MIT license for code, documentation and original synthetic fixtures, external dependencies separately licensed.
