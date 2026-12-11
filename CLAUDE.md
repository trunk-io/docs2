# Working in this repo

Mintlify docs site. `docs.json` holds the navigation; content is `.mdx` under
the product directories. Preview locally with `mint dev` (see CONTRIBUTING.md).

## Scripts

### `scripts/embed-nav-icons.py` — navigation icons

Run this after editing any product icon SVG, and commit the regenerated
`docs.json`:

```sh
python3 scripts/embed-nav-icons.py
```

A navigation `icon` **cannot** point at a repo file — neither a group icon in
`docs.json` nor a page's `icon:` frontmatter. Mintlify
rewrites such a path to `/_mintlify/image/<project>/<path>`, which is unsigned,
so CloudFront answers `403 MissingKey`: the sidebar `<img>` loads nothing and
the group header shows a blank gap where the icon belongs. This is specific to
nav icons — anything inside a page, including a `<Card icon="...">`, is
rewritten to a *signed* `mintcdn.com` URL and loads fine, so leave those as
plain paths.

So the icons are inlined into `docs.json` as `data:` URIs, which Mintlify has no
reason to proxy. The SVGs under `assets/icons/` stay the source of truth; the
script regenerates the inlined copies from them. Add a new product icon by
dropping the SVG in `assets/icons/` and adding a `group -> path` entry to the
script's `GROUP_ICONS` map (or `PAGE_ICONS`, for a page's frontmatter icon).

If Mintlify ever signs nav-icon URLs, drop the entry and restore the plain path.
Built-in icon names (`"flask"`, Lucide/Font Awesome) are unaffected by this bug
and can be used instead of a custom SVG at any time.

### `scripts/sync-changelog.py` — changelog navigation

Regenerates the changelog nav across the sites it appears on from each
`changelog/*.mdx` frontmatter. See the script's docstring.

## Conventions

- **Custom SVGs are authored solid black.** `styles.css` inverts them for dark
  mode, so do not add theme variants or use `currentColor` — it resolves to
  black inside an `<img>` and defeats nothing, but the literal color is what the
  stylesheet's comment documents.
- **`<Columns cols={n}>` accepts 1-4.** A larger value is not an error and does
  not fail the build; it just does not render that many across.

## Runners and Workspaces pages

`runners/` and `trunk-workspaces/` used to be generated from
`apps/firewatch/docs` in `trunk-io/trunk-cloud`. That sync is removed, so these
pages are edited here like any other. The `.sync.json` files and the
"Generated in trunk-io/docs2" comments are leftovers of the sync. Runners
pages are public; Workspaces pages stay gated (below).

## API reference

All API pages are in the **API Reference** tab, under `/api`. The tab has two
top-level groups: **Getting started** (`api.mdx`, `api/*.mdx`) and
**Resources**, which nests one collapsed group per v2 OpenAPI tag, then
Webhooks and the **Legacy API** group. Nest new resources inside Resources: a
top-level group renders with a separator, and the resources are meant to read
as one list. The v2 endpoint groups generate their pages from `openapi-v2.json`
into `/api/<tag>/<slug>`, and the legacy group from `openapi.json` into
`/api/v1/<slug>`. In page text, v2 is "the API" and v1 is "the legacy API".
Product guides that use the API, such as `merge-queue/using-the-queue/api`,
stay in their product's tab. The old product URLs redirect to `/api` in
`docs.json`.

## Hidden API pages

The three v2 endpoints that Trunk's analytics-cli and test-runner plugins call
are deliberately **not** in `docs.json`: `POST /v2/test-collections/{id}/uploads`,
`POST /v2/test-collections/{id}/quarantine-status` and
`POST /v2/test-collections/{id}/all-quarantined-tests`. Their shapes follow what
the CLI needs and may change with it, so each has a page reachable only by URL:
a `hidden: true` `.mdx` under `flaky-tests/reference/api-reference/v2-internal/`
that renders the operation from `openapi-v2.json`. When a re-synced spec has
operations no page lists, do not add these three to the sidebar. Their
descriptions in the spec start with "**Internal.**", which marks them.

The legacy Flaky Tests endpoints (`/flaky-tests/*` in `openapi.json`) are
retired, so no page renders them; their old `/api/v1/<slug>` URLs redirect to
the matching API pages. They stay in `openapi.json` because it is
exported from trunk1's public-api (`build_docs`), which still defines them as
stubs. Don't add pages for them. The Flaky Tests migration guide
(`api/v1/migrate-flaky-tests`) is `hidden: true`; link it only from
`api/v1.mdx` (the changelog's old links aside).

## Redirects

- A redirect's `destination` must be a plain `<page>.mdx` (or `/`), never a
  directory page (`<dir>/index.mdx`), in any spelling: `/<dir>`, `/<dir>/` and
  `/<dir>/index` all fail. Mintlify's auth proxy treats such a destination as
  gated and sends a signed-out reader to `app.trunk.io/mintlify-login`, though
  the page itself is public. Signed-in readers are redirected normally, so the
  break shows only when you are signed out. `public: true` does not help.
- To redirect to a directory page, serve it from `<dir>.mdx` beside `<dir>/`:
  the URL stays the same. Relative links resolve against the **file**, so a
  moved file's relative links must change (write them absolute). Do not add a
  `/<dir>/index` → `/<dir>` redirect: Mintlify reads that source as `/<dir>`, so
  the page redirects to itself.
- `python3 scripts/check-redirects.py` enforces this in CI. `--live <url>`
  requests every source signed out; a daily job runs it against docs.trunk.io,
  because a change on Mintlify's side would pass the static check.
- The site root is `/`; there is no `/welcome`.
- A URL with no page does not return a 404. Because some pages are gated,
  Mintlify sends it to `app.trunk.io/mintlify-login`, and Google records a
  redirect to a sign-in page. So when a page moves or is deleted, add a
  redirect for its old URL. The redirects at the end of the list map URLs
  from the GitBook site (`/check/*`, `/merge/*`, `/references/cli/*` and so
  on), taken from the Wayback Machine, to their current pages.
- A destination inside an OpenAPI `directory` that `docs.json` names (such as
  `/api/v1/...`) is a generated endpoint page with no `.mdx` file. The check
  accepts it without looking for a file.

## Agent setup prompts

`dynamic-ci/setup.mdx` and `runners/setup.mdx` are prompts a customer gives
their own coding agent. The agent fetches them, signed out, as markdown:
`https://docs.trunk.io/dynamic-ci/setup.md` and
`https://docs.trunk.io/runners/setup.md`. Each is `hidden: true` and not in
`docs.json`. Do not move or rename them: the Trunk app and the Dynamic CI
Getting started page give these URLs to customers. They moved here from
trunk2 (TRUNK-24915); this is now the only copy.

- Static files in this repo are not public (they go through the sign-in), so
  a prompt must be a page. Its `.md` export is the prompt.
- The title is the frontmatter `title`; the body has no `#` heading.
- Write to the customer's agent, in the order it acts: reply first with
  questions, then access, edits, checks, pull request, report. The Runners
  prompt ends with the agent opening a pull request. The Dynamic CI prompt
  goes on until the `TRUNK_API_TOKEN` secret exists and the pull request is
  merged, because it is safe to merge (Learning mode, fail open) and records
  nothing until it merges.
- State only what the docs and the published action already promise. A prompt
  that runs ahead of a release breaks a customer's CI. Where public sources
  disagree, follow what the service does (trunk2
  `docs/trd/dynamic-ci-configuration.md`).
- The agent has no Trunk session. App links are for the user; the agent
  fetches only docs links. Write app links with no org slug
  (`https://app.trunk.io/dynamic-ci/...`). Link docs pages by their `.md` URL.
- Every Dynamic CI YAML example must pass the setup checks in trunk2
  `rs/crates/github-actions-parser` (`dynamic_ci.rs`, `matrix_wiring.rs`).
  When the action's inputs, outputs or wiring rules change, update the prompt
  with the docs.
- Runners prompt decisions (Eli Schleifer, 2026-11-21/22): the shadow run is a
  new workflow file beside each existing one (`ci.trunk-shadow.yml`), never
  copied jobs; only x86-64 Linux jobs are supported; labels set no `memory`
  (only a job that fails for memory adds `..memory=high`); no rollback switch
  (revert the pull request, or delete the shadow files).

## Gated sections

Workspaces is restricted per page with `groups:` frontmatter (`["firewatch"]`).
It lives in the **Overview** tab's sidebar rather than in a tab of its own:
Mintlify filters gated *pages* out of the navigation but leaves the emptied tab
behind, so a tab of its own would show the product name to signed-out visitors.
Nested under Overview the shell is an empty group, which does not render, and
the tab still has `index` to stand on. Empty group names do remain in the page's JSON payload — they are not
secret, just not displayed.

A tab marked `"hidden": true` is invisible to everyone, authorized users
included, but its pages stay reachable by URL and still render that tab's own
sidebar. That is how Changelog works.

## Search indexing

Mintlify adds `<meta name="robots" content="noindex">` to every page it counts
as hidden: a page in a hidden tab, a `hidden: true` page, or one missing from
`docs.json`. `docs.json` sets `seo.indexing` to `"all"` so the Changelog, whose
tab is hidden, is still indexed. With that setting, a page stays out of search
only if its frontmatter says `noindex: true`, so give every `hidden: true` page
`noindex: true` as well.

## Descriptions without a subtitle

- Frontmatter `description` is both the subtitle under the title and the
  page's `<meta name="description">`; Mintlify has no way to set one without
  the other.
- To keep a page's social preview text with no subtitle, leave out
  `description` and set `og:description`. Frontmatter can only override meta
  tags `docs.json` declares, which is why `seo.metatags` declares
  `og:description` as `""`; without it the key is silently dropped. It also
  fills `twitter:description`. The page still has no plain meta description.

## Verifying a change

Mintlify's checks pass on things that are visibly broken — an out-of-range prop
or an icon that 403s fails nothing. For anything visual, open the branch's
preview deployment and look at it:

```sh
id=$(gh api repos/trunk-io/docs2/deployments --jq '.[0].id')
gh api repos/trunk-io/docs2/deployments/$id/statuses --jq '.[0].environment_url'
```

The sidebar renders client-side, so curl will not show it. When checking an
image, read its `naturalWidth` — a broken image is present in the DOM and
reports 0.
