# AGENTS Guidelines for This Repository

This repository contains the Chainstack Developer Portal built with Mintlify. When working on the project interactively with an agent (e.g. the Codex CLI) please follow the guidelines below for efficient documentation development and maintenance.

## Public repo — no internal info

This repository is public, and every page renders publicly at [docs.chainstack.com](https://docs.chainstack.com) (and is republished as `llms-full.txt`, per-page `.md`, and through the MCP server). The PR itself — description, screenshots, commit messages, sample payloads — is public too, and gets indexed and cached. Never include:

- **Secrets** — API keys, tokens, private keys, credentials. Use placeholders like `YOUR_API_KEY`.
- **Internal infrastructure** — internal hostnames, cluster names, dashboards (Grafana, BetterStack), admin/backoffice URLs.
- **Customer data** — names, PII, account or usage details.
- **Unreleased material** — features, pricing, or roadmap that isn't public yet.
- **Internal references** — YouTrack ticket links, internal Slack threads, internal-only notes.

A secret committed to a public repo is compromised even after you delete or force-push it — rotate it.

## 1. Use Mintlify Development Server

* **Always use `mint dev`** for local preview.
* **Test at** http://localhost:3000.
* **Do _not_ deploy to production** during agent development sessions.
* **Run link checks** with `mint broken-links` before submitting PRs.

## 2. Two-product architecture

The docs use Mintlify's product switcher with two products:

- **Cloud** — managed blockchain infrastructure (docs in `docs/`)
- **Self-Hosted** — deploy on your own infrastructure (docs in `docs/self-hosted/`)

Both products share the same `docs.json` for navigation. When adding pages, make sure you add them under the correct product.

## 3. Keep documentation structure consistent

When creating new documentation:

1. Install Mintlify CLI: `npm i -g mint` (Node.js v20.17.0 or later; not Node.js 25)
2. Run dev server: `mint dev`
3. Check for broken links: `mint broken-links`
4. Validate build: `mint validate`
5. Follow existing patterns for consistency

## 4. MDX file requirements

Every MDX file must start with YAML frontmatter:

```yaml
---
title: "Clear, specific title"
description: "Concise description for SEO and navigation"
---
```

Never forget to add new files to `docs.json` navigation.

## 5. Navigation management

When adding new documentation:

1. **Create MDX file** in appropriate directory (`docs/`, `reference/`, or `recipes/`)
2. **Add frontmatter** with title and description
3. **Update `docs.json`** to include file in navigation (without `.mdx` extension)
4. **Test navigation** works in local preview

## 6. Release notes workflow

The documentation has two products with separate release notes:

- **Cloud** — managed blockchain infrastructure (`changelog.mdx` + `changelog/` directory)
- **Self-Hosted** — deploy on your own infrastructure (`docs/self-hosted/release-notes.mdx` + `docs/self-hosted/changelog/`)

### Cloud release notes

Creating release notes requires three steps:

#### Step 1: Update `changelog.mdx`
Add a new entry within `<Update>` tags on top of the previous one, with the new date in the label and the button link. Write one or two facts as short sentences. For three or more, write a short lead and one bullet per change, never one dense paragraph. Don't copy the prose of older entries.
```mdx
<Update label="Chainstack updates: December 31, 2025" description=" by Your Name" >

**Protocols**. Your update content here.

<Button href="/changelog/chainstack-updates-december-31-2025">Read more</Button>
</Update>
```

#### Step 2: Create changelog file
Create `changelog/chainstack-updates-december-31-2025.mdx` with same content (without `<Update>` tags).

#### Step 3: Update navigation
In `docs.json`, in the Cloud product's `Release notes` tab, add the newly created file name (without `.mdx`) between `changelog` and the previous release notes entries:
```json
"pages": [
  "changelog",
  "changelog/chainstack-updates-december-31-2025",
  "changelog/chainstack-updates-previous-entry"
]
```

### Self-Hosted release notes

#### Step 1: Update `docs/self-hosted/release-notes.mdx`
Add a new `<Update>` entry at the top:
```mdx
<Update label="Chainstack Self-Hosted v1.0.0: January 28, 2026" description="">

**Initial beta release**. Your update content here.

<Button href="/docs/self-hosted/changelog/chainstack-self-hosted-v1-0-0-january-28-2026">Read more</Button>
</Update>
```

#### Step 2: Create changelog file
Create file in `docs/self-hosted/changelog/` using format `chainstack-self-hosted-v1-0-0-month-day-year.mdx`. The page title should match the label.

#### Step 3: Update navigation
In `docs.json`, in the Self-Hosted product's `Release notes` tab, add the new changelog page.

## 7. Mintlify components usage

Use appropriate components for content:

| Component | Use Case |
| --------- | -------- |
| `<Note>` | Helpful supplementary information |
| `<Warning>` | Important cautions and breaking changes |
| `<Tip>` | Best practices and expert advice |
| `<Info>` | Neutral contextual information |
| `<Check>` | Success confirmations |
| `<Steps>` | Sequential instructions |
| `<CodeGroup>` | Multiple language examples |
| `<Tabs>` | Side-by-side information |
| `<Accordion>` | Progressive disclosure |
| `<Card>`, `<CardGroup>` | Highlighting content |
| `<Frame>` | Wrapping images with alt text |

Keep callouts short — one or two sentences. A callout is a glanceable alert, not a container for long explanations; if the content runs to a paragraph or more, move it into normal prose and keep only the key takeaway in the callout.

## 8. Code examples

When adding code examples:

* Include complete, runnable examples
* Use `<CodeGroup>` for multiple languages
* Specify language tags on all code blocks
* Include realistic data, not placeholders
* Use `<RequestExample>` and `<ResponseExample>` for API docs

## 9. Writing style guidelines

Follow the established style guide:

* **Use sentence case** for everything (not Title Case)
* **Active voice** over passive voice
* **American English** spelling
* **Oxford comma** in lists
* **Escape dollar signs** with backslash (`\$`) in MDX files
* **Bold UI elements** when referencing them
* Use `>` for UI clickthrough paths

## 10. API documentation

For API reference documentation:

* Document all parameters with `<ParamField>`
* Show response structure with `<ResponseField>`
* Include both success and error examples
* Use `<Expandable>` for nested object properties
* Always include authentication examples

## 11. Image management

When adding images:

* Place in `images/` directory
* Use descriptive filenames
* Wrap in `<Frame>` component
* Always include alt text
* Optimize for web (compress large images)

## 12. Node options master list

`node-options-master-list.json` is the main file for this Developer Portal where all the available node options are kept up to date. If you need a custom table with whatever options you want, you feed the master list to an LLM and generate your own table.

Relevant tables (updated on every master list change):

- `nodes-clouds-regions-and-locations.mdx`
- `protocols-networks.mdx`

When updating:

1. Edit `node-options-master-list.json`
2. Regenerate dependent tables
3. Verify changes display correctly

**Node-type naming in the generated tables:** use the current product names — **Global Node** (the `global` node type) and **Dedicated Node**. Trader Nodes were deprecated on December 1, 2026, so do not emit them. Do **not** emit **Elastic** (the deprecated name for Global Node). In `protocols-networks.mdx` the **Support** column reads `Global Node, Dedicated` and the availability headers are `Global Node Mainnet Support` / `Global Node Testnet Support`.

## 13. Quality checklist

Before submitting changes:

- [ ] All code examples tested
- [ ] Build validated with `mint validate`
- [ ] Links checked with `mint broken-links`
- [ ] New files added to `docs.json`
- [ ] Frontmatter includes title and description
- [ ] Images optimized and have alt text
- [ ] Follows sentence case convention
- [ ] Dollar signs escaped with backslash (`\$`)
- [ ] UI elements are bolded
- [ ] No Title Case used

## 14. Common tasks

### Add New Tutorial
1. Create MDX file in `docs/`
2. Add frontmatter with protocol prefix (e.g., `ethereum-tutorial-...`)
3. Update `docs.json` navigation
4. Include complete code examples
5. Add to relevant protocol's tooling page

### Add New API Method
1. Create MDX file in `reference/`
2. Use API documentation components
3. Include request/response examples
4. Update `docs.json` navigation
5. Test interactive features

### Add New Recipe
1. Create MDX file in `recipes/`
2. Keep it concise and focused
3. Include working code snippet
4. Update `docs.json` navigation

## 15. Development commands

| Command | Purpose |
| ------- | ------- |
| `mint dev` | Start local preview server |
| `mint validate` | Check content and OpenAPI specs, then run a strict build |
| `mint broken-links` | Check for broken links |
| `mint a11y` | Check accessibility (color contrast, alt text) |
| `mint openapi-check <file>` | Validate a single OpenAPI specification |
| `mint update` | Update the CLI to the latest version |

## 16. MCP server integration

The [Chainstack MCP server](https://docs.chainstack.com/docs/chainstack-mcp-server) at `https://mcp.chainstack.com/mcp` searches and fetches these docs (`search_docs`, `get_doc_page`) and also manages nodes, the faucet, and pricing. The older docs-only server at `https://docs.chainstack.com/mcp` still works but is deprecated.

* Both are streamable HTTP (not SSE)
* Agents retrieve pages by search, so keep each section self-contained and specific

## 17. Troubleshooting

### Common Issues

**"mint dev not running"**
```bash
mint update
```
If it still fails, check the Node.js version (v20.17.0 or later, not 25), delete `~/.mintlify/`, and run `mint dev` again.

**"Page loads as 404"**
- Ensure running in directory with `docs.json`
- Check file is added to navigation
- Verify frontmatter is valid YAML

**"Broken links found"**
- Use relative paths for internal links
- Check file exists at specified path
- Ensure `.mdx` extension not included in links

**Mintlify schema validation fail**
- Make sure you update to the latest Mintlify version in your local dev environment

## 18. Important guidelines

* **Never use Title Case** - always sentence case
* **Never mix abbreviated and non-abbreviated** date formats
* **Always test code examples** before publishing
* **Always run link checker** before PR
* **Never commit without updating** `docs.json` for new files

---

Following these practices ensures consistent documentation quality, maintains the established style guide, and enables efficient content management. Always preview changes locally and check for broken links before submitting pull requests.