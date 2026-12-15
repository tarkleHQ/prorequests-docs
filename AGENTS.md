# ProRequests Docs: rules for every editor, human or agent

This repo is the Mintlify site served at `https://prorequests.com/docs` (Mintlify deployment `pro-requests`, preview
`https://pro-requests.mintlify.site/docs`, base path `/docs`). The prorequests.com Worker (`prorequests-site`, `worker/index.js`) proxies
`/docs`, `/_mintlify/*` and `/mintlify-assets/*` to Mintlify and rewrites Mintlify's address to prorequests.com.

## Scope
- Guides for agencies using ProRequests: services, Stripe, discounts, store pages, requests, forms, email intake, clients, white label,
  branding and domain, team, integrations and settings.
- No marketing copy and no features that aren't on a screen in the app. The app has no public API, API keys, MCP server or CLI. The AI
  components (request summary, reply drafts, org insights) exist in code but are not shown anywhere in the app yet; do not document them
  until they are.

## Facts
- Check every claim against the app code (`tarkleHQ/prorequests`) or the live app before writing it. A ticket, a plan or memory is a lead,
  not evidence.
- Quote UI labels exactly as the app shows them, in bold: **Enable Stripe**, **Approve draft**.
- The app's ProRequests plans are **Portal** and **Portal Pro**. Don't state prices or the trial length; they change.
- Demo names: the agency is always "Riders".

## URLs
- Every page path is a public URL under `/docs`. Never rename or move a page without adding a redirect in `docs.json`.
- `/docs/mcp` is Mintlify's docs MCP server. Do not create a page at `mcp`.

## Writing
- Second person, active voice, sentence-case headings, short paragraphs.
- Frontmatter: `title` and `description` on every page.
- Internal links are root-relative without `/docs` and without an extension: `/get-started/quickstart`.
- Use Mintlify components (`<Steps>`, `<Card>`, `<Columns>`, `<Note>`); no raw HTML or inline styles.
- Add every new page to `navigation` in `docs.json`.

## Editing workflow
- Mintlify deploys every push to `main`. Before pushing: `mint validate` and `mint broken-links` must pass.
