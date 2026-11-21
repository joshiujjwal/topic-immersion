# Topic Immersion

An editorial, HTML-first guide to learning a subject from first principles, with a human-curated trail through books, videos, courses, podcasts, essays, communities, and screen stories.

**Status:** Working MVP

**Live site:** https://joshiujjwal.github.io/topic-immersion/

## Stack

- Semantic HTML, CSS, and browser-native JavaScript
- A checked-in JSON resource catalog; no backend or runtime framework
- Node.js 22, `node:test`, Playwright, ESLint, and Prettier for development
- GitHub Pages for static hosting

## Getting started

```sh
npm ci
npx playwright install chromium
npm run dev
```

Open the address printed by the development server. Run the checks with:

```sh
npm run check
```

`npm run check` includes formatting, lint, catalog tests, and browser tests. There is no build step. The site is served from `src/`; the Pages workflow deploys that directory as-is.

## Curated topics

The original Sales, Business Strategy, Large Language Models, Violin, and Painting
guides remain in the expanded fifteen-subject collection. Added subjects: AI Literacy,
Python, Cybersecurity, Personal Finance, Investing, Data Analysis, Spanish, Cooking,
Photography, and Climate Science. Search covers reviewed subjects and their aliases;
it does not generate or fetch arbitrary-topic recommendations.

### Search-interest research

Reviewed [Google's U.S. Year in Search 2025](https://trends.withgoogle.com/year-in-search/2025/us/)
and [Google's explanation of the report](https://blog.google/products-and-platforms/products/search/year-in-search-2025/)
on November 21, 2026. These report rising searches, not a ranked list of learning
subjects. U.S. DeepSeek interest provides adjacent context for AI Literacy; the other
nine additions are editorial choices, not demonstrated Trends leaders. Direct
Google Trends Explore requests returned HTTP 429, so no current comparison or
numeric popularity claim is made.

## Reading layout

The landing page is an alphabetical, dictionary-style index with search at the top.
Typing filters entries immediately and highlights matching title text; selecting a
subject opens a newspaper-style guide at a shareable `?topic=<id>` URL. Reload and
browser back/forward work without a backend. Motion respects reduced-motion settings.

The presentation takes its cues from antique broadsheets: an oversized centered
masthead, marginal editorial notes, an edition strip, warm paper, black ink,
double rules, serif body type, justified desktop copy, and a primer drop capital.
Complete resource sections flow down three ruled newspaper columns on wide screens,
rather than sitting in aligned card rows. The primer and starting path
sit alongside each other; narrow screens reflow into a single reading column.
All recommendations, annotations, and review dates remain visible, without nested
scroll areas or truncated text. The desktop topic chooser fits within a 900px-tall
viewport at 1440px wide.

## Project structure

```text
src/                         Deployable static site
  data/topics.json           Curated topics and recommendations
  catalog.js                 Catalog validation and search
  app.js                     Browser interaction and rendering
tests/                       Catalog and browser behavior tests
docs/spec.md                 Product and editorial contract
docs/adr/                    Architecture decision records
.github/workflows/           Checks and GitHub Pages deployment
```

## Contributing

Start by running the existing checks. For each behavior, write one test, observe the expected assertion failure, implement the smallest complete change, then rerun the relevant tests. Review the complete diff and recommendation sources before publishing.

Do not add speculative recommendations or copied publisher descriptions. Each populated category has exactly three verified picks; explain why an inapplicable category is omitted. Pull requests must include test output and manual evidence for accessibility or visual changes. Never publish secrets or unreviewed content.

## Content maintenance

Each topic has ten stable category slots. A populated slot has exactly three directly linked, annotated resources; an empty slot has an editorial reason. Resource records carry a verification date, and three different in-topic resources form the suggested starting path. Recheck links and access claims when revising recommendations.

The original five-subject collection has 138 recommendations; the ten additions
bring 120 more. Dates represent
editorial source review, not a guarantee of continued availability. Some providers block
automated access, require accounts, or change terms; no prices, ratings, or streaming
availability are inferred. Movies and television are cultural context, not instruction.

To add or update a topic, edit `src/data/topics.json`, preserve the ten category IDs
and their order, provide a primer and sources, and point `startHere` at three distinct
resource IDs. Use direct provider destinations and original annotations. Run
`npm run check`, review the rendered topic at mobile and desktop widths, and recheck
the linked material before committing.

## Publishing

GitHub Actions checks changes before packaging only `src/` for Pages. A successful push is not proof of deployment; confirm the live page and its project-prefixed asset and catalog URLs.

### Verification evidence

The automated suite covers catalog invariants, all curated guides, aliases, ambiguous
and unknown queries, retryable catalog errors, explicit loading states, narrow-screen
layout, safe text rendering, and resource-text contrast. Desktop/mobile screenshots
and provider-link checks are recorded in the development session, outside the Pages
artifact. A human editorial and assistive-technology review is still recommended;
automated checks are not a substitute for either.

Checks include doubled text size, desktop/mobile page-height budgets, live glossary
filtering, safe highlights, reduced motion, reloadable guide URLs, and history navigation.
The initial release's deployed HTML, styles, modules, and catalog were verified under
the real project URL. This redesign must be checked there again before being called deployed.
