# Topic Immersion — Task Breakdown

## How to use this file

For each behavior, write one test, observe the intended assertion failure, implement the smallest complete change, rerun the test, and review the diff. Start a session by running existing tests. Never treat a broken harness as a meaningful red phase.

Each phase is an evidence gate: passing checks and human review are required before release. Record test output and manual evidence; do not claim review that did not happen.

## Phase 0: Foundation

- [x] Confirm product scope and author the first specification.
- [x] Set up Node scripts, linting, formatting, and isolated test server.
- [x] Add an accessible HTML shell and prove it with a browser test.
- [x] Review AI context files and setup instructions.

## Phase 1: Core experience

- [x] Implement and test catalog validation/search through the public catalog interface.
- [x] Complete the Sales topic end-to-end before scaling the catalog.
- [x] Add search, reset, ambiguous match, no-match, and recoverable error behavior.
- [x] Render foundations, concepts, starting path, categories, and annotated cards.
- [x] Review all catalog sources and completeness constraints.

## Phase 2: Remaining topics

- [x] Curate Business Strategy and cover it with catalog and browser acceptance tests.
- [x] Curate LLMs and cover it with catalog and browser acceptance tests.
- [x] Curate Violin and cover it with catalog and browser acceptance tests.
- [x] Curate Painting and cover it with catalog and browser acceptance tests.
- [x] Verify every category is populated with three items or has an editorial omission reason.

## Phase 3: Polish and harden

- [x] Finish the responsive editorial design and automated accessibility checks.
- [x] Test all dependencies under `/topic-immersion/`.
- [x] Verify malformed catalog, fetch errors, unsafe URLs, and retry behavior.
- [x] Review keyboard path, focus, contrast, and mobile screenshots.
- [x] Replace oversized cards with a compact newspaper layout; prove reduced desktop/mobile page heights without removing content.
- [ ] Obtain human editorial and assistive-technology review before a formal v1 release.

## Phase 4: Ship

- [x] Gate GitHub Pages publication on all quality checks.
- [x] Confirm repository availability and GitHub authentication.
- [x] Review the public diff and curate content before pushing.
- [x] Verify the live site, assets, catalog, one search path, and external links.
- [x] Update README, project instructions, and release evidence after verification.

## Phase 5: Glossary redesign and catalog expansion

- [x] Replace the chooser with an alphabetical dictionary index and top search.
- [x] Filter entries while typing, highlight title matches safely, and respect reduced motion.
- [x] Open newspaper-style guides at shareable URLs; verify reload, browser history, unknown IDs, and section fragments under the Pages prefix.
- [x] Preserve the five launch guides and curate ten additional subjects with 120 checked resources, three distinct starting steps, and specific format omissions.
- [x] Review U.S. Google Year in Search 2025 and document the evidence limits: these additions are editorial, not a verified top-ten learning-topic ranking; direct Explore requests returned HTTP 429.
- [x] Review UI diff, content-editor evidence, and responsive screenshots. Pass tracked-file formatting, ESLint, six catalog tests, and 23 Chromium tests, including all fifteen guides and layout budgets.
- [x] With user approval, format `goal.md` locally while leaving it untracked and excluded from publication; the complete `npm run check` release gate now passes.
- [ ] Obtain human editorial/assistive-technology review and verify a new live deployment before publishing the redesign.

## Phase 6: Antique broadsheet presentation

- [x] Replace the compact wordmark with a centered newspaper masthead, marginal notes, and a ruled edition strip.
- [x] Use warm paper, black-ink serif typography, justified desktop copy, drop capitals, and compact editorial rules without external fonts or image assets.
- [x] Flow complete resource sections down three ruled columns rather than aligned rows, with readable single-column mobile and enlarged-text layouts.
- [x] Observe the new column-flow assertion fail, implement the layout, and pass the complete check: six catalog tests and 24 Chromium tests.
- [x] Review desktop/mobile index and guide screenshots and the full presentation diff; preserve all fifteen topics and existing search/navigation.
- [ ] Commit and deploy this presentation revision after review.

## Parking lot

- Current Google Trends comparisons when access is available.
- Content editing interface or external catalog storage.

## Lessons learned

- Planning confirmed the workspace is not itself a Git repository; keep this project isolated in its own directory.
- Duplicate resource URLs reject the whole catalog intentionally. Replace duplicate picks rather than weakening validation.
- Provider pages can return HTTP 200 while pointing to the wrong book or video. Check the title and destination after redirects.
- The browser fixture must use a fresh isolated copy of `src/` so a reused server cannot test stale content.
- Subtle metadata needs the same 4.5:1 contrast as other small text; keep the browser contrast regression test.
- Measure full-page height when reducing scroll. Use rem-based column minimums that collapse at enlarged text sizes, and do not leave an empty topic-view spacer on the chooser.
