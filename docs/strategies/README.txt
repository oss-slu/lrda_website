WHERE'S RELIGION? / OSS-SLU — STRATEGY HANDOFF PACKAGE
PREPARE BY MATHEW for OSS-SLU
December 3, 2026 | Version 1.0

Deliverables
  Product_Strategy.pdf       Dated unified product strategy, Appendix C 3.
  Community_Strategy.pdf     Dated unified community strategy, Appendix C 4.
  Strategy_Cover_Notes.pdf   Brief cover note for each strategy.
  Matching .docx files       Editable Word copies of the same manuscripts.

Scope and source control
  Web and mobile are equally active release channels, as explicitly
  confirmed by the project lead on December 3. This overrides mobile
  retirement/out-of-scope language in an existing media design proposal.
  Active scope does not certify current app-store or production status.

  Canonical strategy destination: lrda_website/docs/strategies.
  Both repositories are covered by this one product/community strategy pair.
  Web/API: oss-slu/lrda_website
    65261b4859e4447fd23179d181934894feff0e65
  Mobile: oss-slu/lrda_mobile
    f4484bc1a932110e20a73df9cf9e42627010d027
  Both main revisions were verified against GitHub December 3, 2026.

Assessment basis
  Previously supplied Product Strategy.pdf and Community Strategy.pdf,
  plus user-provided Appendix C sections 3 and 4:
  https://github.com/oss-slu/handbook_tech_lead/blob/main/C.%20Templates.md
  Template blob: 10512f3d4da5296947b3e63fd44e644474b98b5c.

Evidence boundaries
  The documents distinguish code observations, repository-reported earlier
  strategy and profiling, historical metrics, bounded live PR samples,
  primary external references and proposed targets. No interviews, fresh
  experiments, current usage counts or acceptance decisions are invented.
  Application tests and production/device workflows were not executed for
  this documentation-only task. Raw unseen draft feedback is not claimed.

Updating
  Edit source/product_manuscript.json and source/community_manuscript.json,
  plus source/*_cover_note.json when revision notes change. From web root:

    python3 docs/strategies/source/assemble_manuscripts.py
    python3 docs/strategies/source/build_documents.py --pdf-engine cairo
    pnpm exec prettier --write "docs/strategies/source/*.json"

  DOCX generation uses Python's standard library. PDFs can use LibreOffice
  or pycairo; explicit Cairo was used here. Inspect pagination after edits.
  PDFs contain selectable text, with an editable SVG opportunity tree.

Reproducing evidence
  The standard-library metrics script accepts --repo, --ref and --output.
  Use the corresponding pinned SHA above and source/repository_metrics_web.json
  or source/repository_metrics_mobile.json as the output. Preserve separate
  populations: commits, author-name strings, PRs, reviews and product users
  are different measures. The fixed cutoff is December 3, Chicago time.
  Live PR timestamps, query and sampling limits are stored separately for
  each repository in source/live_pr_sample_{web,mobile}.json.

    python3 docs/strategies/source/draw_opportunity_tree.py

  The diagram script uses Pillow and DejaVu Sans. Proposed tests and outcomes
  are labeled; the graphic does not establish measured product improvement.

Before submission / handoff
  Confirm workflow policy, migration choices, proposed owners and targets.
  Update the evidence register when real participant results or feedback
  become available. Publishing these artifacts does not submit the assignment.
