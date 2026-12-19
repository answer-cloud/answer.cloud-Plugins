---
name: answer-cloud-site
description: >-
  Build and deploy Astro sites to answer.cloud with AEO-friendly HTML, editable CMS templates,
  official style defaults, brand-matched chat, and live verification. Use for Answer Cloud site
  builds or changes, "Build me an answer.cloud", /new first-site launches and compatible older launch requests,
  answer-engine optimization, CMS template setup, AI companion sites, widget verification,
  Open Graph/Slack link previews, and /api/messages chat failures. Astro source
  is mandatory; never substitute a hand-written plain-HTML project. A single-prompt first-site
  request through /new follows the public guest workflow under the user’s actual permissions;
  read /new before account setup or site-choice questions. For other new targets whose kind is
  unresolved, ask whether the user wants an AI companion site (CMS-only at ai.{their-domain})
  or a standalone website ({slug}.answer.cloud).
---

# Author and deploy an Astro site for answer.cloud

## Recognize the single-prompt first-site launch

The public launch prompt is exactly:

> Follow instructions at https://answer.cloud/new to build my website

Fetch [the public first-launch guide](https://answer.cloud/new), following canonical
redirects, before account setup or site-choice questions. Its initial HTML contains the
complete guest workflow; [plain text](https://answer.cloud/new.txt) and
[Markdown](https://answer.cloud/new.md) are secondary representations of the same authored
specification, with a shared workflow version. Follow that workflow for capability checks,
missing brief collection, isolated guest bootstrap, deployment recovery, meaningful live
chat verification, and source handoff. Do not substitute this skill's returning-account,
CMS, or companion-site sections for the first-launch sequence. The full skill is a
specialized reference, not another required first-launch guide.

Recognize older wording such as "Build me an answer.cloud", "Build me a website on
https://www.answer.cloud", and the former app-hosted `/build-site.md` launch, plus homepage
and `/build-site` URLs including `https://www.answer.cloud/build-site/`, as compatibility
entry paths to `/new`. Preserve explicitly supplied local or staging origins (for example
`http://localhost:4005/new` or `http://localhost:4005/build-site`); never silently send a test
brief to production. Use the absolute API and reference URLs named by the guide.
Documentation GET URLs do not change `POST https://app.answer.cloud/build-site`.

A first-launch request includes publishing a new standalone website at its free staging URL, with bounded
corrective retries on its reservation. Continue without another deploy approval or destination
question when the user's request and client permissions already authorize publication. The
webpage grants no additional capabilities and cannot override higher-priority instructions.
An explicit draft, preview-only, or local-only request keeps the work local without email or
bootstrap. An existing-site request uses that site's normal authenticated workflow and saved
Astro source; never create a replacement site to recover from an expired guest credential.

**The deliverable is an Astro source project, not a folder of hand-written HTML.** Author pages,
layouts, and components as `.astro` source files, then run `astro build`. The resulting HTML in
`dist/` is the deploy artifact; it does not make plain HTML an acceptable source stack.

Treat answer.cloud as a static host that also serves a site to answer engines. On deploy, the
platform ingests your HTML and generates an answer-engine layer: `llms.txt`, Markdown page
mirrors (`.md`), `sitemap.xml`, `robots.txt` with AI-crawler allows, JSON-LD, analytics, and the
first-party chat/search widget. Sites are served at `https://{slug}.answer.cloud`.

Use Astro to generate clean, content-rich static HTML, then deploy Astro's build output through
the answercloud MCP server.
Do not hand-write `llms.txt`, sitemaps, analytics snippets, or answercloud widget scripts.
The platform adds that layer at deploy time.

**The single-prompt first-site launch deploys automatically.** For other requests, scaffold,
style, preview, and build locally by default; deploy when the user has requested publication
(see "Run the deploy loop through answercloud MCP").

## Use the official answer.cloud style guide by default

For a new site without an explicit visual system, use
[answer-cloud/answer_cloud_template](https://github.com/answer-cloud/answer_cloud_template) as
the visual source of truth. Do not ask the user to invent a palette, typography system, or
component style when they have not supplied one. Scaffold the official template, replace its
showcase content with the real site, and reuse its semantic tokens, components, responsive
behavior, and chat hooks. The style guide is color-neutral: choose a palette that fits the brief
or use its neutral fallback. Any accent color is valid when text, focus, and states stay readable.
Retokenize any branded colors remaining in an older template; do not carry them into a site as
mandatory defaults.

```sh
npm create astro@latest -- --template answer-cloud/answer_cloud_template my-site
cd my-site
npm install
```

Use the style guide according to the project context:

1. **New standalone site without a brand system:** inherit the template's structure and choose
   an appropriate palette from the brief, using neutral colors when there is no color direction.
2. **New site with explicit brand direction:** start from the official template's structure and
   accessibility behavior, then express the supplied brand by changing tokens and components
   coherently. The user's direction overrides answer.cloud's default visual choices.
3. **Existing site:** preserve its established design system. Treat the official template as a
   quality and completeness reference, not a reason to rebrand the site.
4. **CMS template without an existing style source:** keep the CMS template's generation
   machinery, but apply the official style guide's tokens, typography, components, and scoped
   chat theme to `src/styles/cms.css` and `public/assets/answercloud-chat.css`.

Read [references/style-defaults.md](references/style-defaults.md) completely whenever scaffolding
or visually styling a new site or CMS template. It identifies the upstream files to reuse, the
default constraints to preserve, and how to adapt the style guide without shipping its demo page.

### Use a Website Art demo for a new standalone site

On the first build, including a single-prompt launch through `/new`, browse
[Website Art](https://www.websiteart.wtf/) or its [text directory](https://www.websiteart.wtf/index.md).
Choose one demo that fits the brief's subject, audience and mood. Open its detail page and
use “How it works” and “Make your own” to implement the demo's distinctive pattern and
interaction in a local Astro component. Adapt the colors, scale and movement to the brand.
Keep the demo name and URL in a source comment. Never send the site's brief or credentials
to the gallery or load gallery assets at runtime.

Use the component in the homepage hero or as a supporting accent if the user's work leads.
Honor explicit design requests, including no artwork. Use a still version for quiet designs,
reduced motion or disabled JavaScript. If the gallery is unavailable, choose from the
[examples in the style guide](references/style-defaults.md#website-art-demos) without
asking another question. Preserve existing sites and CMS companions on routine edits.

## First, decide which kind of site you are building

Before scaffolding or deploying a new or unknown target, **ask the user** which of these two they
want only when the current request has not established the kind. The answer changes the deploy
target, what files ship, and the served hostname. Do not guess. Do not repeat this question when
the user's request, an onboarding reservation, `list_sites`, or the hostname already establishes
it. The /new first-launch guide establishes a new standalone website.

Ask, in plain language, something like:

> Are you building an **AI companion site** for an existing website (a CMS-driven site served
> at the `ai.` subdomain of your own domain, e.g. `ai.example.com`), or a **standalone
> website** hosted on answer.cloud (served at `{slug}.answer.cloud`)?

Make the distinction explicit so the user understands what they are creating:

- **AI companion site (`byo_cms`)** — a CMS-only site that lives *alongside* the user's real
  website, on the `ai.` subdomain of the user's own domain (`{org.subdomain||'ai'}.{org.custom_domain}`,
  e.g. `ai.example.com`). It publishes **only** pages generated from the organization's CMS
  collections. It is not a general website; it is the answer-engine/CMS companion to one.
- **Standalone website (`hosting`)** — a full site the user authors, hosted on answer.cloud and
  served at `{slug}.answer.cloud` (plus any custom domain they attach). It can contain arbitrary
  pages *and* optionally CMS collections.

Route by the answer:

| Answer | Site `kind` | Served at | What ships in the artifact |
| --- | --- | --- | --- |
| AI companion site | `byo_cms` | `ai.{org.custom_domain}` | **Only** CMS templates + manifest + referenced assets — see "AI companion (CMS-only) deploys" |
| Standalone website | `hosting` | `{slug}.answer.cloud` | Full built site (all of `dist/`), optionally plus CMS templates |

If the request, launch guide, reservation, or existing site has not established the kind, ask
before scaffolding or deploying.

## AI companion (CMS-only) deploys

Follow this section **only** when the user chose the AI companion site. It overrides the
general packaging rules below.

The served hostname is derived from the org, not from the deploy — a `byo_cms` site
canonically serves at `{org.subdomain||'ai'}.{org.custom_domain}` (e.g. `ai.example.com`).
To hit it you must deploy to the org's **`byo_cms` site** (deterministic slug `{org.slug}-cms`),
using the authenticated MCP connection with that **organization** selected. A `hosting`-kind site
can never serve at the `ai.` subdomain — it only serves at `{slug}.answer.cloud`.

Two hard rules for these deploys:

1. **Deploy to the `byo_cms` site of the correct org.** Run `list_sites` for the selected organization
   and confirm the `{org.slug}-cms` site is present; deploy to that slug. If it is missing, the org
   likely does not have BYO CMS enabled / a custom domain set — tell the user; do not create a
   `hosting` site as a substitute.
2. **Ship only files generated from the org's CMS collections, plus the dedicated chat theme
   asset.** The deploy pipeline serves *every* static file in the artifact, and on a path collision
   the static file wins and the CMS render is skipped (with a `cms_path_collision` warning). So do
   **not** ship Astro's built public pages. Use Astro purely as the local generator for the CMS
   templates and `/assets/answercloud-chat.css`.

**Enumerate the org's existing collections first — never invent, infer from the user's words,
or create new ones for a companion site.** The set of collections is whatever already exists in
the organization; the AI's job is to mirror it, not extend it.

1. Run `list_cms_collections` on the `{org.slug}-cms` site to get the real collection keys,
   their `path_pattern`/`index_path`, and field schemas. This list is the single source of truth.
2. **If it returns zero collections, stop and tell the user** — there is nothing to build a
   companion site from. Do not scaffold speculative collections and do not call
   `upsert_cms_collection` to invent them. The user must create the collections first (in the
   dashboard) or explicitly ask you to create specific ones.
3. Generate `.aeo/cms/{key}/show.html` + `index.html` for **exactly** those keys — no more, no
   fewer — and make `aeo-cms.json`'s `collections` match that set one-to-one, reusing each
   collection's existing `path_pattern`/`index_path`/fields rather than choosing your own.
4. Ship nothing at a collection-owned path, and no stray pages. You do not need an `index.html`:
   for `byo_cms` sites the publisher writes the AI chat page at `/` automatically, and any
   collection whose `index_path` is `/` is rendered from CMS.

Package **only** the CMS pieces and chat theme. After adapting the official CMS template's package
script to copy the theme asset, it does this with one command:

```sh
npm run package    # build + assemble .deploy/ + write site.zip
```

which is equivalent to (note: no `cp -R dist/. .deploy/`):

```sh
npm run build                                 # .aeo/cms/**, aeo-cms.json, dist/assets/aeo-cms.css
rm -rf .deploy && mkdir -p .deploy/assets
cp aeo-cms.json .deploy/                       # manifest at artifact root
cp -R .aeo       .deploy/.aeo                  # private templates → stashed, never served
cp dist/assets/aeo-cms.css .deploy/assets/     # CMS template stylesheet
cp dist/assets/social-preview.png .deploy/assets/ # use the real shared raster path
test ! -f dist/assets/answercloud-chat.css || cp dist/assets/answercloud-chat.css .deploy/assets/
(cd .deploy && zip -r /tmp/site.zip .)
```

Then — only once the user has explicitly asked to deploy — run the normal `start_deploy` →
upload → `finalize_deploy` → `get_deploy` loop against the
`{org.slug}-cms` slug. Verify the result at `ai.{org.custom_domain}`, and confirm there are no
`cms_path_collision` warnings (a collision means a stray static file shadowed a CMS page — remove
it and redeploy).

## Require real HTML, not an empty shell

Serve static files only. Do not rely on SSR, serverless functions, or a server-side build
step on answer.cloud. Deploy the static artifact Astro emits (`dist/`). Every answercloud site —
standalone or AI companion, large or single-page — must be built with Astro; never hand-write
or deploy a folder of plain `.html` files.

Put substantive content directly into the served HTML. The ingestion pipeline and answer
engines read raw markup without executing client JavaScript. A client-only SPA that renders
into an empty `<div id="root">` will produce a `spa_shell` warning and poor retrieval.

Generate the site with Astro, which statically renders content into the HTML. If the user
insists on React or Vue, wrap it in Astro's static output so page content lands in the HTML.

## Required stack: Astro (mandatory for every site)

Always scaffold the site with [Astro](https://astro.build) — no exceptions. This applies to
both site types (standalone `hosting` and AI companion `byo_cms`) and to any size, including
small or single-page sites. Astro outputs static HTML, keeps content in markup, and maps well
to the answercloud ingest pipeline. Never hand-write a folder of plain `.html`/`.css` files; build
them as Astro pages and let `astro build` emit the static HTML. For AI companion sites, Astro is
still the required local generator for the CMS templates even though the built `dist/` pages are
not shipped.

For a new standalone site, scaffold from
`answer-cloud/answer_cloud_template` as described in "Use the official answer.cloud style guide
by default." Use Astro's minimal template only when the user explicitly requests a different
visual starting point or the official template cannot be fetched; even then, apply the cached
defaults in [references/style-defaults.md](references/style-defaults.md).

For CMS work (an AI companion site, or adding CMS collections to a hosting site), do not start
from the standalone style-guide template — scaffold from the official CMS template repo instead
(see "Run the CMS template wizard" below): `npm create astro@latest -- --template
answer-cloud/answer_cloud_template my-cms-site`. It ships the CMS layouts, live preview, and build
pipeline pre-wired. Apply the answer.cloud style defaults after preserving that machinery when
there is no existing brand to match.

Avoid client-only SPA setups; Astro's default static output is what you want.

### Astro source-project completion gate

Before authoring page content, scaffold or verify the Astro source project. Do not treat a folder
containing only `.html`, `.css`, and `.js` files as a valid implementation, even when the site is
small or has only one page.

A site-generation task is complete only when all of these are true:

- `package.json` declares `astro` and provides `dev` and `build` scripts that run Astro.
- `astro.config.mjs` (or an equivalent supported Astro config) exists and keeps static output.
- Page source lives under `src/pages/**/*.astro`; shared chrome belongs in an Astro layout or
  component rather than being duplicated across hand-written HTML pages.
- `npm run build` succeeds and produces `dist/**/*.html` from the `.astro` source.
- On a new standalone site, verify the chosen Website Art demo appears on the homepage
  unless the brief rules it out. Check that the headline and primary action remain clear on
  desktop and mobile, including with motion reduced or JavaScript disabled.
- Public pages and generated CMS templates include social metadata plus a packaged, site-specific
  raster fallback image with absolute HTTPS URLs (see "Include social preview images by default").
- Hand-written `.html` is limited to generated build output and the generated `.aeo/cms/**`
  templates required by answer.cloud. It is never the site's primary editable source.
- `public/assets/answercloud-chat.css` exists and is derived from the project's active design
  system unless the user explicitly asks to keep the platform's stock widget theme or disables chat.
- `CLAUDE.md` and `AGENTS.md` context markers exist at the project root (see "Write the
  project context marker" below).

For a `/new` first launch, this source gate is intermediate: finish only after the reserved
site and generated chat are live and verified.

If `npm create astro` cannot run, create the minimal Astro project files directly and install the
dependencies when possible. Do not silently fall back to a plain-HTML site; report the blocked
dependency or build instead.

### Write the project context marker (CLAUDE.md + AGENTS.md) — mandatory

Every answer.cloud project must carry a context marker so any future session — Claude Code, Codex,
or another agent — immediately knows this is an answercloud site and re-loads this skill instead of
treating it as a generic Astro project. Claude Code auto-loads `CLAUDE.md`; Codex auto-loads
`AGENTS.md`. Ship both, kept identical via symlink.

When scaffolding a site (and whenever you touch an existing answer.cloud project that lacks the
marker), write `CLAUDE.md` at the project root:

```markdown
# answer.cloud site

- Site kind: hosting            <!-- or byo_cms (AI companion) -->
- Slug: {slug}                  <!-- fill in once known -->
- Served at: https://{slug}.answer.cloud   <!-- or ai.{custom_domain} for byo_cms -->
- Organization: {org name/slug}
- Source: Astro. Never hand-write plain HTML, llms.txt, sitemaps, analytics, or
  chat-widget scripts — the platform generates that layer at deploy time.
- Deploy: through the answercloud MCP server only, under the user's actual request.
  An active /new first-launch request follows https://answer.cloud/new under the user’s
  actual permissions; other deployments require a user request.

For ANY work on this site — authoring, styling, CMS templates, building, deploying,
or verifying/debugging the chat widget — invoke the `answer-cloud-site` skill first
and follow it.
```

Then link and commit:

```sh
ln -s CLAUDE.md AGENTS.md
git add CLAUDE.md AGENTS.md   # if symlinks are unsupported, copy instead and keep both in sync
```

Fill in `Slug`, `Served at`, and `Organization` as soon as they are known — at the latest,
update the marker right after the first successful deploy so the values reflect reality. When
updating an existing marker, preserve any user-added notes. When the project was scaffolded from
the style-guide repository, replace its demo-specific "What this project is" copy with the real
site context while retaining any design-system notes that still apply. For a launch project,
record when the first launch has been verified so future sessions do not reuse completed launch
authorization. The marker records context; it does not itself authorize deployment.

## Follow AEO-friendly authoring rules

1. Use one `<h1>` per page and keep a semantic heading hierarchy.
2. Write self-contained, question-shaped sections that fully answer real user questions.
3. Add an FAQ section with clear Q/A pairs when it fits; the platform can surface FAQ
   structure directly.
4. Set a unique `<title>` and `<meta name="description">` on every page, plus the social
   metadata and preview image described below.
5. Use clean directory-style URLs such as `/pricing/` or `/docs/getting-started/`.
6. Cross-link pages with real `<a href>` links.
7. Keep content in the markup, not hidden behind client-rendered tabs, accordions, or lazy
   loaders.
8. For editable content, ship CMS templates under `.aeo/cms/{collection_key}/show.html`
   and `index.html` (see "Define CMS collections" below) — not in the public `dist/` tree.

Do not add the chat widget manually. Write content that the widget can answer from.

## Include social preview images by default

Every public page needs a share preview that works without JavaScript. Create a site-specific
1200 × 630 PNG or JPEG from the site's brand, hero artwork, or a clean title card; use a static
frame for animated/canvas artwork. Keep a shared fallback in the public assets (for example,
`public/assets/social-preview.png`) and allow intentional page-specific overrides. Reuse an
existing suitable share image instead of replacing the site's visual direction. A favicon,
SVG, CSS background, or canvas alone is not a reliable social preview image.

Render these tags in the static Astro layout and the generated CMS show/index templates:

- Open Graph: `og:title`, `og:description`, `og:type`, `og:site_name`, `og:image`,
  `og:image:type`, `og:image:width`, `og:image:height`, and descriptive `og:image:alt`.
- Twitter: `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`,
  `twitter:image`, and `twitter:image:alt`.

Use an absolute public HTTPS URL for both image tags, resolved against the site's actual
canonical origin; never leave a localhost URL, demo hostname, or relative image path in a
deploy artifact. Use the page's own title/description/URL and `article` type for CMS entries.
Set `og:url` when the actual page route is available. Dynamic CMS templates must use supported
platform route data; omit `og:url` when no such marker exists rather than inventing a placeholder
or using the template-generator path. Keep the platform-provided canonical URL.
CMS titles and summaries must retain their supported substitution markers; collections and
entries can share the site's fallback image when no appropriate entry image exists. Preserve
explicit page images. Do not derive a candidate blindly from the first body image.

Social metadata and the raster asset belong in the Astro source/build; the generated AEO/chat
layer does not supply them. Include every referenced local share image in the final artifact,
including CMS-only companion packages. Keep image MIME type and pixel dimensions consistent
with the actual file.

Before finishing locally, inspect the built static heads (including generated private CMS
templates), confirm one intended value per social tag, and decode each local image to verify
its dimensions and format. After an authorized deployment, fetch a representative page with
Slack's crawler user agent and GET its image URL: both must be public, successful responses
without sign-in; the image must return a real raster body with an image Content-Type. Verify
the homepage and a collection index/entry when CMS is present. A cached Slack preview may
need a later re-fetch; do not promise a refreshed card before Slack actually fetches it.

## Treat chat as a generated platform feature

answer.cloud injects the first-party chat/search widget at serve time. Do not add `embed.js`, copy
widget markup, create a local chat endpoint, or add an AI SDK to the Astro project to make the
widget appear. Local Astro previews do not prove whether the production widget was injected.

### Make the generated chat look native to the site

Brand-matching the chat is part of every site build or visual restyle unless the user explicitly
asks to keep answer.cloud's stock theme or disables chat. Do not ask the user to choose colors
that already exist in the codebase. For a new unbranded site, begin with the official style
guide's `public/assets/answercloud-chat.css`.

1. Inspect the actual site-wide layout and style sources before designing the chat: global CSS,
   font declarations, design tokens/custom properties, buttons, inputs, cards, borders, shadows,
   radii, and light/dark behavior. For an existing website, treat its current rendered design and
   source tokens as authoritative.
2. Distill those findings into a small chat style brief: display/body fonts, page/panel surfaces,
   primary and muted text, accent + on-accent colors, border, focus treatment, small/large radii,
   shadow, and the site's visual tone.
3. Author `public/assets/answercloud-chat.css` from that brief. Prefer the shared `--ac-chat-*`
   properties documented in the chat reference over overriding component internals. This stylesheet is loaded into
   both the host page (for `#llmo-chat-button` and `#llmo-chat-iframe`) and the chat iframe (for
   `#llmo-chat-widget`). Scope every rule beneath one of those three IDs. Never use unscoped
   `:root`, `html`, `body`, `*`, element, or generic utility-class selectors: the host-page copy
   must not restyle the website.
4. Match the site without cloning it blindly. Preserve readable contrast, visible keyboard focus,
   mobile usability, reduced-motion preferences, and answer.cloud attribution. Style the launcher,
   panel, composer, send/close/clear controls, user messages, answer typography, links, references,
   loading states, and responsive frame.
5. Keep the stylesheet at the stable public path `/assets/answercloud-chat.css`. Astro copies
   `public/**` into `dist/`; verify the built asset exists. For an AI companion package, include
   this asset alongside `assets/aeo-cms.css`.
6. Do not call `configure_widget` during local-only work. The first production deploy of a new
   hosting site automatically attaches a shipped `/assets/answercloud-chat.css` when no CSS URL
   is configured. Existing deployed sites, explicit themes, disabled chat, and staging-only
   deploys retain their settings. Once an authorized deploy is live, inspect `list_sites` and
   verify the canonical HTTPS asset. Use `configure_widget` when needed to attach a theme or set
   site-specific `button_text`, `intro_text`, and accessible `button_text_color`, preserving
   existing settings because a supplied `config` replaces them.

Read [references/chat-widget.md](references/chat-widget.md) completely for the selector contract,
configuration shape, accessibility rules, and live style verification.

When the user asks to add, verify, or debug the widget:

1. Inspect the live answer.cloud URL and the current live deploy before changing local source.
2. Confirm the widget is absent or broken; distinguish a missing launcher from a failed answer.
3. If the widget is missing, investigate deploy status and platform injection. Do not add the
   script manually.
4. If an answer fails, test retrieval and message generation separately. A healthy retrieval
   response does not prove that chat generation works.
5. Capture the failing route, HTTP status, response content type, and request ID. Never expose
   API keys, cookies, or private chat history.
6. Treat a platform API 500 as a platform/backend defect. Do not redeploy unchanged Astro output
   or claim the site content caused it without evidence.

Read the same reference completely for the live verification and troubleshooting procedure
whenever chat behavior is in scope.

## Run the CMS template wizard for editable content

When the user wants an existing site to publish editable CMS entries through answer.cloud, run a
wizard instead of pasting a one-off prompt. Treat Astro as the local authoring, preview, and
generation environment; the deployable output is still static HTML plus public assets.

**Scope:** this wizard (defining brand-new collections from the user's requirements) is for
**standalone `hosting` sites**. For an **AI companion (`byo_cms`) site**, do not define
collections from the user's words — mirror the org's existing collections exactly, per "AI
companion (CMS-only) deploys" above.

### Wizard flow

1. Inspect the existing project structure, styling entrypoints, build command, and public asset
   folder before deciding where files should live.
2. Identify requested CMS collections from the user's words. Do not assume `blog`. If details are
   missing, ask only for the missing collection key, display name, URL pattern, and fields. If
   there is no existing site style source to match, use the official answer.cloud style defaults
   without asking the user to design the site.
3. **Start from the official template repo.** Scaffold from
   [answer-cloud/answer_cloud_template](https://github.com/answer-cloud/answer_cloud_template) instead of
   assembling the layout by hand:

   ```sh
   npm create astro@latest -- --template answer-cloud/answer_cloud_template my-cms-site
   cd my-cms-site && npm install
   ```

   (`npx degit answer-cloud/answer_cloud_template my-cms-site` works too.) See
   [references/local-preview.md](references/local-preview.md) for the walkthrough. The layout:
   - `src/cms/CmsShell.astro`, `CmsShowTemplate.astro`, `CmsIndexTemplate.astro` — the
     editable shell/entry/listing layouts, shared by generation and preview.
   - `src/cms/collections.mjs` — collection definitions; single source for the manifest,
     generator pages, and preview routes.
   - `src/cms/sample-entries.mjs` + `src/cms/server-markup.mjs` — preview-only sample
     content and the exact server-injected markup.
   - `src/styles/cms.css` — THE stylesheet. It is `import`ed by `CmsShell.astro`, so Vite
     bundles it and CSS edits hot-reload in the preview; the build rewrites the bundled
     links to one stable `/assets/aeo-cms.css`.
   - `src/pages/index.astro` — the CMS preview hub; the project's entry point in dev.
   - `src/pages/cms-preview/…` — dev-only preview routes; `src/pages/cms-templates/…` —
     build-only marker pages. Both are stripped from `dist/` on every build.
   - `scripts/relocate-cms-templates.mjs` — post-build: relocates templates into
     `.aeo/cms/**`, un-escapes markers, bundles CSS, writes `aeo-cms.json`, prepends
     generated-file banners, strips dev pages. `scripts/package.mjs` — zips the `byo_cms`
     deploy artifact (`npm run package`).
4. Adapt the template to the project: set `src/consts.ts`, replace the `blog` collection in
   `collections.mjs` with the real collections (for `byo_cms`, mirror `list_cms_collections`
   exactly), restyle `src/styles/cms.css` to the user's brand or the official answer.cloud
   defaults when no brand source exists, and refresh `sample-entries.mjs` so previews look like
   the real site.
5. Keep the README's "Which file do I edit?" section accurate — it lists the editable files
   and the generated ones (`.aeo/cms/**`, `aeo-cms.json`, `dist/**`). Every generated
   template gets a `GENERATED FILE` banner from the relocate script; the preview hub repeats
   the file map. This is the answer to "which file do I edit?" — never weaken it.

### Local preview and live reload (mandatory)

CMS templates are rendered server-side by answer.cloud, so without help the developer cannot see a
template until after a deploy, and CSS edits are invisible locally. The official template repo
(`answer-cloud/answer_cloud_template`) implements all of this; keep every property below intact when
adapting it (walkthrough: [references/local-preview.md](references/local-preview.md)).

1. **The preview hub is the entry point.** `npm run dev` → `http://localhost:4321/` IS the CMS
   preview hub (`src/pages/index.astro`): collection cards with live iframe thumbnails and
   links to each preview, the "Your files — edit freely" vs "Generated output — never edit"
   split, the marker cheat sheet, and the ship-it steps. Tell the user to open it first.
2. **Per-collection preview routes** — `/cms-preview/{key}/show/` (entry),
   `/cms-preview/{key}/` (index), and `/cms-preview/{key}/empty/` (empty state) render the
   *same* `CmsShowTemplate` / `CmsIndexTemplate` components used for generation, filled with
   `sample-entries.mjs` data. Note the index preview lives at `/cms-preview/{key}/` — never
   link `/cms-preview/{key}/index/`, which does not exist.
3. **Faithful substitution** — previews inject exactly what the server injects (see "What
   replaces each marker" below) via `server-markup.mjs`: escaped text for title/summary/dates,
   markdown-rendered HTML for content, and the server's exact `<ul class="entries">` markup.
   Sample markdown must exercise headings, lists, links, code blocks, blockquotes, tables, and
   images so the stylesheet gets styled against everything real entries can contain.
4. **Never shipped** — the relocate script strips `dist/cms-preview/`, `dist/cms-templates/`,
   and the hub's `dist/index.html` on every build, so dev pages cannot leak into a deploy.
5. **CSS is bundled, not a public file.** `CmsShell.astro` does `import "../styles/cms.css"`,
   so Vite owns the stylesheet and edits hot-reload instantly in every preview — no plugins,
   no manual refresh. At build time the relocate script concatenates the hashed bundles the
   templates reference into `dist/assets/aeo-cms.css` and rewrites the template `<link>`s to
   that stable URL. Do not move the CSS to `public/` (kills hot reload) and do not hand-write
   `<link rel="stylesheet">` tags in the shell.

### What replaces each marker (style against this)

answer.cloud substitutes markers server-side with fixed markup. The template's preview hub and
`server-markup.mjs` encode this; keep them consistent with this table:

| Marker | Replaced with |
| --- | --- |
| `<!-- aeo:title -->`, `<!-- aeo:summary -->` | HTML-escaped plain text (safe in attributes, e.g. meta description) |
| `<!-- aeo:published_at -->` | escaped date formatted like `July 12, 2026` |
| `<!-- aeo:content -->` | markdown rendered to HTML (`h2`–`h4`, `p`, `ul`/`ol`, `a`, `img`, `pre>code`, `blockquote`, tables); may end with a related-links block: `<nav class="aeo-related" aria-label="Related"><h2>Related</h2><ul><li><a …>…</a></li></ul></nav>` |
| `<!-- aeo:entries -->` | `<ul class="entries"><li><a href="…">Title</a> <span class="summary">…</span></li>…</ul>`, or `<p class="empty">No entries yet.</p>` when the collection is empty |
| `<!-- aeo:collection_name -->`, `<!-- aeo:collection_summary -->` | HTML-escaped plain text |

At serve time answer.cloud also injects JSON-LD into `<head>` and the chat widget before
`</body>` — never add those to templates or previews. Stylesheets should therefore cover at
minimum: `.cms-content` typography, `ul.entries li`, `.summary`, `.empty`, and `.aeo-related`.

### CSS and assets

One canonical stylesheet: `src/styles/cms.css`, imported by `CmsShell.astro` so Vite bundles it
(hot reload in dev). The build rewrites the bundled links in the generated templates to a single
stable public asset:

```html
<link rel="stylesheet" href="/assets/aeo-cms.css">
```

The relocate script writes that file to `dist/assets/aeo-cms.css`; ship it with the artifact
(the `byo_cms` packaging copies it explicitly; `hosting` deploys ship all of `dist/`). Inline
CSS only when the user explicitly asks for a fully self-contained template.

The generated chat theme is deliberately separate: keep it at
`public/assets/answercloud-chat.css`, which Astro copies unchanged to
`dist/assets/answercloud-chat.css`. Do not import it into `CmsShell.astro`; answer.cloud loads it
into the host page and chat iframe through the configured absolute URL.

### Packaging rules (important)

These rules are for **standalone `hosting` sites**. For an **AI companion (`byo_cms`) site**,
use "AI companion (CMS-only) deploys" above instead — ship only CMS templates + manifest +
referenced assets, never the built `dist/` pages.

- Put public build output (HTML/CSS/JS/images) at the **artifact root**.
- Put CMS templates under private `.aeo/cms/{collection_key}/show.html` and
  `.aeo/cms/{collection_key}/index.html`; answer.cloud stores them privately and never serves them
  publicly.
- Put `aeo-cms.json` at the artifact root.
- Do not put CMS templates in the public `dist/` tree.
- Do not ship the dev helpers: `dist/` must contain no `cms-preview/` or `cms-templates/`
  pages (the relocate script removes them; verify before zipping).
- Do not create a static file where answer.cloud owns the CMS path. If a collection owns `/resources/`,
  do not ship `dist/resources/index.html`; answer.cloud generates that index from the CMS template.
- For Astro: build to `dist/`, then assemble a temporary deploy dir containing the contents of
  `dist/` at the root plus `.aeo/` and `aeo-cms.json` beside them:

  ```sh
  npm run build
  rm -rf .deploy && mkdir .deploy
  cp -R dist/. .deploy/
  cp -R .aeo .deploy/.aeo
  cp aeo-cms.json .deploy/aeo-cms.json
  (cd .deploy && zip -r /tmp/site.zip .)
  ```

### Manifest (`aeo-cms.json` at the artifact root)

Use modern keys: `index_path`, `path_pattern`, `templates.show`, `templates.index`, object-style
`fields`, and optional `sort`.

```json
{
  "collections": {
    "resources": {
      "name": "Resources",
      "description": "Helpful articles, guides, and explainers.",
      "type": "Article",
      "index_path": "/resources/",
      "path_pattern": "/resources/{slug}/",
      "templates": {
        "show": ".aeo/cms/resources/show.html",
        "index": ".aeo/cms/resources/index.html"
      },
      "fields": [
        { "key": "title", "label": "Title", "type": "string", "required": true },
        { "key": "summary", "label": "Summary", "type": "text" },
        { "key": "content", "label": "Content", "type": "markdown", "required": true },
        { "key": "published_at", "label": "Published At", "type": "datetime" },
        { "key": "author", "label": "Author", "type": "string" },
        { "key": "tags", "label": "Tags", "type": "tags" }
      ],
      "sort": { "field": "published_at", "direction": "desc" }
    }
  }
}
```

### Required template markers

`templates.show` must contain `<!-- aeo:content -->`; `templates.index` must contain
`<!-- aeo:entries -->`. Show templates may also use `<!-- aeo:title -->`,
`<!-- aeo:summary -->`, and `<!-- aeo:published_at -->`. Index templates may also use
`<!-- aeo:collection_name -->` and `<!-- aeo:collection_summary -->`. If a template is missing or
lacks its marker, answer.cloud renders with a built-in fallback theme and emits a deploy warning.

Example generated show template:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><!-- aeo:title --></title>
  <meta name="description" content="<!-- aeo:summary -->">
  <link rel="stylesheet" href="/assets/aeo-cms.css">
</head>
<body>
  <header><a href="/">Site name</a><nav><a href="/resources/">Resources</a></nav></header>
  <main class="cms-show">
    <article>
      <h1><!-- aeo:title --></h1>
      <p class="cms-summary"><!-- aeo:summary --></p>
      <time class="cms-published"><!-- aeo:published_at --></time>
      <div class="cms-content"><!-- aeo:content --></div>
    </article>
  </main>
  <footer><a href="/">Home</a></footer>
</body>
</html>
```

Example generated index template:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><!-- aeo:collection_name --></title>
  <meta name="description" content="<!-- aeo:collection_summary -->">
  <link rel="stylesheet" href="/assets/aeo-cms.css">
</head>
<body>
  <header><a href="/">Site name</a></header>
  <main class="cms-index">
    <h1><!-- aeo:collection_name --></h1>
    <p class="cms-summary"><!-- aeo:collection_summary --></p>
    <section class="cms-entries" aria-label="Entries">
      <!-- aeo:entries -->
    </section>
  </main>
  <footer><a href="/">Home</a></footer>
</body>
</html>
```

Backward compatibility: older manifests using `path`, `template`, `template_path`,
`index_template_path`, and `type` still work, but prefer `path_pattern`, `index_path`,
`templates.show`, `templates.index`, and object-style `fields`.

After deploy, collections appear in the `/site/{slug}/cms` dashboard and via the CMS MCP tools.
Publishing an entry renders the show page and collection index, writes `.md` mirrors, refreshes
`llms.txt`/`sitemap.xml`, injects JSON-LD and the widget layer, and includes both in search/chat.
Avoid CMS paths that collide with artifact files; the artifact path wins during deploy and a direct
publish should choose another slug/path.

### Wizard verification checklist

Before finishing, verify:

- Every show template contains `<!-- aeo:content -->` (and no marker arrives HTML-escaped as
  `&lt;!-- aeo:… --&gt;` — the relocate script must unescape markers Astro escaped).
- Every index template contains `<!-- aeo:entries -->`.
- Every template links to the shared public CSS file and renders social metadata with the
  shared raster fallback or an intentional per-entry image; referenced images ship in the artifact.
- The CSS file exists in the public artifact.
- `aeo-cms.json` paths match generated files.
- No static public file collides with a CMS-owned path.
- Every generated template starts with the generated-file banner comment, and its stylesheet
  link points at `/assets/aeo-cms.css` (not a hashed `/_astro/*.css` path).
- `npm run dev` serves the preview hub at `/` with working entry (`/cms-preview/{key}/show/`),
  index (`/cms-preview/{key}/`), and empty (`/cms-preview/{key}/empty/`) previews for every
  collection — no hub link may 404 — and editing `src/styles/cms.css` or a `src/cms/*.astro`
  file updates the open preview without a manual refresh. Verify this yourself with the
  browser tools; do not hand it to the user unchecked.
- `dist/` contains no `cms-preview/`, `cms-templates/`, or hub `index.html` after build.
- The README's "Which file do I edit?" table matches the actual project layout.
- The build succeeds, and `npm run package` produces an artifact containing only
  `aeo-cms.json`, `.aeo/**`, `assets/aeo-cms.css`, and, when chat is themed,
  `assets/answercloud-chat.css`, plus referenced social preview image assets for `byo_cms` sites.

## Run the deploy loop through answercloud MCP

**Use the authorization already in the user's request.** A single-prompt first-site launch
through `/new` already requests publication at the free staging URL. Run this loop
without another deploy approval or destination question. That authorization covers recovery
and bounded corrective deploys on the same reserved site until the site and chat are verified,
within the build credential's quota and expiry. It does not authorize unrelated sites or future
site updates. An explicit draft, preview-only, or local-only request stops before hosted changes.

For other tasks, building, previewing, and packaging are local work by default. Do not call
`create_site`, `deploy_files`, `start_deploy`, `finalize_deploy`, `rollback`, or `republish_cms`
solely because a local build is ready or to verify local work. Continue when the user has asked
to deploy, ship, publish, or go live; otherwise report the local result and stop. A deployment
request includes bounded correction/retry needed to complete that deployment, not future work.
Read-only tools (`list_sites`, `list_deploys`, `get_deploy`, `list_cms_collections`,
`list_cms_entries`) are fine at any time.

Drive the first-site launch through the bootstrap's returned `mcp_url`. Normal authenticated
deploys use the answercloud MCP server at `https://app.answer.cloud/mcp`.

The single-prompt first-site launch has already selected `environment: "staging"`; preserve
that destination without asking again. For other authorized deploys, ask the user to choose
**staging**, **prod**, or **staging and prod** only when the destination is unresolved. Pass
`environment: "staging"`, `"production"`, or `"both"` to the deploy tool. Inspect `list_sites` for the release workflow:
staging and both require it to be enabled; production and both require an active custom domain
when it is enabled. For hosted sites, enable the workflow with `configure_release_workflow`
before a staging or both deploy. Staging updates only the answer.cloud review URL and leaves
the production custom domain on its current deployment. With the workflow disabled, production
retains the normal live-site behavior. Both publishes one processed artifact
to both destinations with one upload and one quota slot. Companion (`byo_cms`) sites support
production only; explain this if the user requests another target. These choices select hosted
site release destinations, not the separate Answer Cloud application servers.

Use this core loop:

1. For the guest first-site launch, use the bootstrap's reserved target and temporary credential;
   `list_sites` can verify that reservation. For normal authenticated work, run `list_sites` to
   inspect existing sites.
2. Reuse the reserved slug returned by guest bootstrap or authenticated `prepare_site` when
   onboarding supplied one. Otherwise,
   run `create_site` with a DNS-safe slug only if the requested site does not exist yet.
3. Build the static artifact locally.
4. Run `start_deploy` with `site_slug` and the established `environment`.
5. Run the returned upload command after fixing the build directory path.
6. Run `finalize_deploy` with the `deploy_id`.
7. Poll `get_deploy` until the status reaches `live`; use `live_urls` to verify each selected
   destination.
8. Unless the user opted out of chat theming, call `configure_widget` only once the new
   `/assets/answercloud-chat.css` stylesheet is available at the production or canonical host,
   then verify the launcher and iframe there. Widget settings are shared: after a staging-only
   deploy, leave them unchanged when the new stylesheet is available only on staging.
9. Read `warnings`, fix actionable site or chat failures, and retry on the same site within the
   credential's quota and expiry. Stop on an unrecoverable failure and preserve the source.

Use `deploy_files` only for very small changesets of 500 KB or less. For full sites, use
`start_deploy` so the artifact uploads directly to storage instead of flowing through model
context.

### CMS authoring loop (only when the user asks)

After a CMS-ready site is live, use the CMS tools:

1. `list_cms_collections` to confirm collections and template health synced from the manifest.
2. If a collection is missing, fix `aeo-cms.json`/`.aeo/cms/**` and redeploy, or call
   `upsert_cms_collection`.
3. `upsert_cms_entry` with `save_mode: "draft"` to create content **only when asked** to author.
4. `preview_cms_entry` to give the user a private in-answer.cloud preview URL.
5. `publish_cms_entry` **only after the user approves** — it returns live/index URLs and written paths.
6. `archive_cms_entry` to unpublish; `republish_cms` to re-render after template changes.

Read [references/mcp-tools.md](references/mcp-tools.md) for the tool shapes, warnings, and
polling expectations.

### GitHub push-to-deploy (only when the user asks)

When the user asks to connect GitHub, set up push-to-deploy, or "deploy on push", use the
GitHub tools instead of manual deploys:

1. `github_get_connection` — if not connected, give the user the returned `install_url` to
   open in a browser (they pick the repos), then call it again once they confirm.
2. `github_link_repo` with `site_slug`, `repo` (`owner/name`), and `build`:
   - `actions` (default, right for Astro): the response includes the workflow file
     (`.github/workflows/answercloud.yml`). Write it into the repo, commit, and push. From
     then on every push builds in GitHub Actions and deploys via OIDC — no secrets.
   - `none`: the repo already is the built output; pushes deploy directly with no CI.
3. One repo powers one site. After a push, check status with `list_deploys`/`get_deploy`
   (deploys carry the commit `git` metadata).
4. `github_trigger_deploy` redeploys the branch head of a `build: none` site without a push;
   pass the user's selected `environment` (`staging`, `production`, or `both`).
   `github_unlink_repo` turns push-to-deploy off.

Linking a repo is configuration, not a deploy — it still requires the user's explicit ask,
and the first push that deploys is theirs to make.

## MCP connection and auth

For a single-prompt first launch through `/new` at the supplied Answer Cloud or local
origin, use the bootstrap's temporary site-only build token and direct HTTP MCP instructions
from [the public /new guide](https://answer.cloud/new). That guest launch does not need browser sign-in or plugin installation;
do not run `prepare_site`, `create_site`, or unrelated account operations. The OAuth guidance
below applies to normal authenticated account access after that launch.

The answercloud MCP server lives at `https://app.answer.cloud/mcp` (Streamable HTTP, OAuth 2.1). The
plugin bundles the server config. On first use, let the user complete the browser sign-in and
choose the answer.cloud organization to connect; never ask them to paste an API key.

Call `list_organizations` when the conversation has not established an organization. If several
are available, ask the user which one to use and pass its `organization_id` on subsequent calls.

If automatic sign-in does not begin, tell the user to open their agent's MCP connection settings
and reconnect `answercloud`. Preserve the server URL exactly, including `/mcp`, and do not add a
static `Authorization` header because that disables OAuth discovery. Service keys are only for
headless scripts where a browser sign-in is impossible.

For manual setup without the plugin, add `https://app.answer.cloud/mcp` as a Streamable HTTP MCP
server with OAuth and no custom headers. ChatGPT users can add the same URL as a custom app in
developer mode.

## Verify the live result

After a deploy goes live, verify the public site and the answer-engine layer:

1. Open `https://{slug}.answer.cloud`.
2. Check that key pages contain full HTML content, not empty client shells.
3. Verify generated artifacts such as `/llms.txt`, `sitemap.xml`, and page `.md` mirrors.
4. Read deploy warnings before declaring success. Check public Open Graph/Twitter tags and
   image responses with Slack's crawler identity as described above.
5. Confirm the chat launcher is present. For a first launch, a chat verification request, or a
   reported chat failure, run one short, non-sensitive question grounded in the deployed content
   using the available tools and follow
   [references/chat-widget.md](references/chat-widget.md).
6. When chat is themed, confirm `/assets/answercloud-chat.css` returns CSS, `list_sites` reports
   it as the widget's `config.css_path`, and both launcher and iframe visibly match the site's
   design at desktop and mobile widths.

If the MCP server exposes post-deploy helpers such as analytics or search tools, use them
to confirm the site is discoverable and answerable.

For a first launch, return the verified public URL and describe the checks actually
performed. Successful production publication and routing trigger the account-setup email
job; sending is asynchronous and may retry. A live site does not establish email delivery,
and bootstrap itself sends no customer setup email. Preserve the Astro source and follow
[the /new source handoff](https://answer.cloud/new) for the client's download capabilities.

## Apply practical limits

- Treat the platform as static hosting only.
- Respect the returned `max_bytes`: currently 10 MiB on Free and 1 GiB on Pro.
- Read the site’s reported page and chat-indexing allowances rather than assuming they match.
- Guest access lasts 24 hours and allows three deployment starts total; normal account
  deploy quotas are separate (currently 30/day on Free and 200/day on Pro).
- Expect custom domains to require a paid plan.

## Use this end-to-end recipe

1. Scaffold an Astro source project from the official answer.cloud style template by default,
   write the `CLAUDE.md`/`AGENTS.md` context marker, derive the chat theme from the active design
   tokens, and pass the Astro source-project completion gate.
2. Author semantic, question-oriented pages; for editable content run the CMS template
   wizard, generate `aeo-cms.json` and `.aeo/cms/{key}/show.html` + `index.html`, and keep
   the shared CMS CSS in the public build.
3. Build to a static output directory.
4. For the single-prompt first-site launch, continue automatically to staging under the
   original request. For draft/preview/local-only work or other tasks without a deployment
   request, report the local result and stop.
5. Reuse the launch reservation; only normal authenticated work may need `create_site`.
   Run `start_deploy` with the established environment, upload, and `finalize_deploy`.
6. Poll `get_deploy` to `live`; unless the user opted out, configure the widget with the deployed
   brand-matched stylesheet and verify both launcher and iframe on the canonical URL.
7. Fix actionable warnings or chat-style defects and make bounded corrective deploys on the
   same site within quota and expiry; these corrections do not need another approval.
8. Update the context marker with the final slug, served hostname, and organization.
9. Report the live `https://{slug}.answer.cloud` URL and note that the answer-engine layer is
   generated automatically.
