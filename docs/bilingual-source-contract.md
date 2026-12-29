# Bilingual source contract (version 1)

Status: source contract v1 is frozen for client development in #126. Source
paths, JSON shapes, allowed fields, identity rules, status behavior, and
validation order below are fixed for v1. The client bundle and integration
are deferred and not agreed; see "Deferred client bundle and integration".
No client agreement is claimed.

The release pipeline and client at snapshot
`d5a90dbf86fc579cf6740a5b519103629afaf3b7` do not read
`content/localizations.json` or localized article bodies. The synthetic files
under `examples/bilingual/` and the ignored development snapshot under
`drafts/126/dev-source/` are fixtures with `provenance: "fixture"`, not
production content or release input. Keep bilingual files out of `content/`
until the client integration exists and the owner approves publication.

## Current single-language pipeline and artifacts

The repository `ifanferdi/portfolio-content` stores source data. The release
workflow in `fantastic-portofolio` reads one content SHA, prepares
`build-content.json`, validates it, builds the site, verifies a staged
deployment, and promotes it. The production client never reads this repository
at request time.

The content repository workflow `.github/workflows/deploy-portfolio.yml`
dispatches a release for a `main` commit. It waits until no release run is
active, checks that the dispatched SHA is still `main`, and calls the app
workflow. The app workflow `.github/workflows/portfolio-release.yml` checks out
the content repository at `main`, rejects a requested revision that differs
from `origin/main`, and checks out that detached revision. Before promotion it
checks the GitHub `main` SHA again, so an older release cannot replace a newer
one.

From `apps/client`, the app workflow runs:

```sh
PORTFOLIO_PAGES_BASE_URL=/portfolio-media/ bun run content:prepare -- \
  --revision "$REVISION" \
  --source "$GITHUB_WORKSPACE/content-repo/content" \
  --out "$RUNNER_TEMP/release"
```

`REVISION` is the pinned content SHA. `--source` points at the `content/`
directory inside the content checkout, not the repository root. `--proof`
selects fixture provenance; release runs require
`provenance: "published"`. The preparer rejects a revision that is not a full
40-character lowercase SHA, a symlinked source root, and a nonempty output
directory. `--published-through` is optional and cannot be in the future. The
source root and every path segment read below it reject symlinks. Manual app
workflow runs accept `verify_only`, which validates and builds without
deploying or promoting.

The preparer writes `build-content.json`, a copy at
`releases/<revision>/build-content.json`, `releases/<revision>/manifest.json`,
hashed assets, and raw source copies (`content.json` and included article
Markdown) under `releases/<revision>/`. The manifest contains the revision,
publication cutoff, provenance, site checks, routes, and file hashes. Existing
release folders also show historical formats with raw article and project
Markdown under `releases/<sha>/`. Those raw release copies
and `manifest.json` are sidecar artifacts, not `PublishedContent`. They are
public release history and must not be edited or used as a translation
carrier. For a single-language source, the preparer writes raw article source
only for articles included at the cutoff. With `content/localizations.json`
present, a compatible bilingual preparer must omit raw base copies or write a
filtered projection that removes every `draft` and `withdrawn` locale string
and body, as described under "Withdrawal and public release output". It must
not copy overlays, drafts, localized bodies, or review records into any
release artifact.

The client Vite build reads `PORTFOLIO_CONTENT_FILE` (normally the prepared
`build-content.json`), validates it with `validatePublishedContent`, replaces
the bundled `src/lib/server/published/published-content.json` import, and
checks production provenance. The built server imports the validated snapshot;
it has no locale or fallback selection. Staged files are verified from the
manifest before promotion, and assets are served under `/portfolio-media/`
with content hashes in their paths. GitHub Pages also publishes the raw
repository content, so drafts and review records must stay outside `content/`
and outside every public branch.

### Legacy source and preparation order

`content/content.json` and `content/articles/<slug>.md` are the legacy
single-language source. The current preparer enforces these source rules:

- Root JSON fields are exactly `version` (`1`), `provenance` (`published` for
  release, `fixture` only with `--proof`), `profile`, `experience`, `skills`,
  `technologies`, `technologyGroups`, `projects`, and `blog`. Extra fields,
  including `homepageProjectSlugs` and `blog.articles`, fail validation.
  `revision` is not accepted in source; preparation adds it to the bundle.
  Apart from `caption`, string values reject whitespace-only text.
- `profile` fields are `name`, `roles`, `hook`, `about`, `portrait`, `resume`,
  `socials`, and `contact`. `socials` has exactly `github`, `linkedin`, and
  `instagram`, each a URL or `null`. `contact` has `heading`, `description`,
  optional `email` (nonempty string or `null`), and `whatsapp` (`{ number,
  message }` or `null`). `resume` is `{ key, mediaType }` or `null`; release
  preparation requires `mediaType` `application/pdf` and a PDF asset with a
  `%PDF-` signature. `portrait` is a media object or `null`.
- `experience` entries have exactly `id`, `organization`, `role`,
  `startMonth`, `endMonth`, `contributions`, and `technologyIds`. Dates use
  `YYYY-MM`; `endMonth` may be `null`. IDs are unique.
- `skills` entries have exactly `name` and `description`; they have no ID.
  `technologies` entries allow `id`, `name`, `iconUrl`, and optional `level`;
  `id` is unique. A source icon is `/assets/...` or a public HTTPS URL. The
  HTTPS form rejects credentials, `localhost` and `.localhost` subdomains,
  single-label hosts, a trailing dot, and IP literals.
- `technologyGroups` entries have exactly `name` and `technologyIds`. Every
  referenced technology exists and appears at most once in a group's
  `technologyIds`; a technology appears in at most one group. Group entries
  have no ID.
- `projects` entries are `slug`, `title`, `typeLabel`, `summary`, `overview`,
  `role`, `contributions`, `technologyIds`, `publishedAt`, `demoUrl`,
  `repositoryUrl`, and `gallery`. `order` is accepted on the source and
  deleted during preparation. Other fields fail. Slugs are unique and use
  lowercase hyphenated slugs. Demo and repository URLs may be `null`.
- `blog` has exactly `categories` and optional `articleSlugs`. Categories have
  exactly `slug` and `name` with unique lowercase hyphenated slugs.
  `articleSlugs`, when present, contains unique strings and every slug resolves
  to an article file. Without `articleSlugs`, article files use sorted filename
  order. When present, files not listed in the index are placed before the
  indexed order; when all files are listed, the index sets their order.
- Media objects allow exactly `key`, `alt`, optional `caption`, and optional
  `webpKey`. `alt` must be a nonblank string. `caption` may be omitted, `null`,
  an empty string, or text. `key` is required. `webpKey`, when not `null`, is
  a second media key. Both resolve under `content/assets/`.
- Media keys reject a leading `/`, backslash, `%`, `?`, `#`, `//`, empty
  segments, `.` and `..` segments, and characters outside
  `[A-Za-z0-9._/-]` with an alphanumeric first character. Image files must
  match their extension and signature for PNG, JPEG, GIF, or WebP. SVG accepts
  only the allowlisted elements and rejects doctype, processing instructions,
  scripts, styles, event attributes, external references, and URL-like
  attribute values. PDF assets must have a `.pdf` extension and PDF signature.
- Arrays in the legacy source and `PublishedContent` v1 may be empty:
  `profile.roles`, `experience`, experience `contributions` and
  `technologyIds`, `skills`, `technologies`, `technologyGroups` and a group's
  `technologyIds`, `projects`, project `contributions`, `technologyIds`,
  `gallery`, blog `categories`, source `articleSlugs`, output `articles`,
  article `sections`, section `paragraphs` and `media`, and article
  `projectSlugs`. String elements in these arrays must be nonblank. Reference
  arrays still reject missing items and duplicates.
- URLs in the published schema are `http`/`https` URLs or safe root-relative
  paths. Local `/assets/...` technology icons are transformed to the media
  base; external HTTPS icons are normalized and must pass the stricter checks
  above.

Each Markdown article sits directly under `content/articles/` with a filename
that is a valid lowercase hyphenated slug. `content/projects/` is rejected when
it contains `.md` files. The frontmatter is JSON between `---` delimiters, not
YAML, and accepts exactly six fields: `slug`, `title`, `summary`,
`categorySlug`, `publishedAt`, and `projectSlugs`. `slug` must equal the file
name. `categorySlug` must exist. `projectSlugs` must contain existing project
slugs without duplicates. `publishedAt` is a valid ISO calendar date or
timestamp with a timezone. Other frontmatter keys fail.

Markdown rendering disables raw HTML output, rewrites images that start with
`assets/`, and sanitizes the result. Image paths outside `assets/` fail
validation. An image key is validated like any asset key, its file and format
must be valid, and the asset is copied under its content hash. The image
renderer escapes `src`, `alt`, and `title` before sanitization. Sanitization
allows default tags plus `img`, keeps `a` `href`/`title` and `img`
`src`/`alt`/`title`, allows `http`, `https`, and `mailto` links, allows only
`http`/`https` for images, and rejects protocol-relative URLs. Raw script or
event attributes and unsafe link schemes do not reach output. The current
preparer does not reject an empty Markdown image `alt`; the bilingual
validation below adds a nonempty-alt requirement for ready localized bodies
without changing legacy source behavior.

Preparation validates the parsed content while articles still include all
dates, then rejects a `projects/` directory containing Markdown, then filters
articles to `publishedAt <= cutoff`. Project arrays are not filtered by the
cutoff in the preparer. It then transforms media and resume keys to hashed
asset paths, adds `revision`, and validates the result again before writing
the bundle. `blog.articleSlugs` is replaced by `blog.articles`; each article
contains its frontmatter metadata, `sections: []`, and sanitized
`markdownHtml`. A future-dated article is still fully validated before the
cutoff filter, while its raw source and image assets are excluded from the
release output. The article appears only after a later release whose cutoff
reaches its `publishedAt`. `revision` is optional in the published type but
required by the Vercel production build and must be a 40-character lowercase
SHA.

The homepage selects up to five projects and three latest published articles
by `publishedAt` descending, then slug ascending. Archive order follows the
processed content, and `articleSlugs` sets the listed article order. The
source has no curated homepage list.

### `PublishedContent` v1 bundle

`build-content.json` is the current client input. Its shape is:

```text
version: 1
revision?: string
provenance?: "fixture" | "published"
profile, experience, skills, technologies, technologyGroups, projects
blog: { categories, articles }
```

`profile.portrait` and `profile.resume` are nullable. `profile.resume` is
`{ key, mediaType }`; it has no language field in this version.
`profile.contact.whatsapp` is `{ number, message }` or `null`; `email` is an
optional nullable nonempty string. `profile.roles` and other string arrays may
be empty. Media objects are `{ key, alt, caption?, webpKey? }` with `key` and
`alt` nonempty, `caption` a string or `null` when present, and `webpKey` a
media key or `null` when present. In the prepared bundle, local media `key` and
`webpKey` values point to hashed asset paths. Published article objects have
`slug`, `title`, `summary`, `categorySlug`, `publishedAt`, `projectSlugs`,
`sections`, and optional `markdownHtml`. Sections have `heading`,
`paragraphs`, and `media`. `PublishedContent` v1 has no locale, translation,
availability, or fallback fields.

## Bilingual source v1

Source contract v1 freezes the optional source shape without changing the
legacy source. It adds `content/localizations.json` and body-only article files
at `content/localizations/articles/<slug>/<locale>.md`. The English slug
remains shared. The base owns identifiers, dates, article order, categories,
project links and relationships, URLs, media order, shared assets, and default
English text. Overlay entries describe translations of existing identities;
they never add a separate record.

The JSON root has exactly `version: 1`,
`migration: "legacy" | "id-required"`, and `entries`. Each entry has `kind`,
`id`, `section` only for `profile` and `experience`, and `locales`. Locale keys
are limited to `id` and `en`; each locale has `status: "draft" | "ready" |
"withdrawn"` and `fields`. Unknown keys and unknown fields are invalid. The
unique identity is `(kind, id, section)` for profile and experience, and
`(kind, id)` for other kinds. A section may not be repeated for one identity,
and entries may not repeat a unique identity. These identity rules are frozen
for v1.

Profile entries use `id: "main"` with sections `roles`, `hook`, `about`,
`portrait`, and `resume`; use the `portrait` and `resume` sections only when
the base value exists. Experience entries use the existing experience ID
with sections `role` and `contributions`. Other kinds use the project slug,
category slug, article slug, skill legacy identity, or technology-group legacy
identity. A missing section in legacy mode keeps the English source for that
section; sections fall back independently. Project and article locales are
selected as whole entries, so all required fields for a locale must be ready
before selecting it. Missing locales are unavailable, with legacy implicit
English as the exception below. No available locale means no public entry.

### Legacy skills and technology-group identities

Legacy skills and technology groups have no explicit `id`. Source contract v1
derives the identity from the lowercase ASCII base English name: `&` becomes
`and`, other runs of non-alphanumeric characters become `-`, and leading or
trailing `-` is trimmed. The derived identity is recorded in the overlay entry
and is never derived from array position. A collision between two derived
identities, or a later base rename that would change an identity, fails
validation until an explicit identity mapping is agreed in a new contract
version. Do not silently regenerate or rename identities. The current legacy
schema rejects an `id` on skills and technology groups, so adding explicit
base IDs or a mapping table changes the source shape and requires a new
contract version.

### Status and implicit English

`ready` means approved and complete. `draft` is incomplete or awaiting approval.
`withdrawn` makes that locale unavailable without deleting the shared record.
Draft and withdrawn values never enter public output. Deleting the base record
removes both versions and its overlays. Adding or updating a locale does not
change shared dates, identifiers, or order.

Implicit legacy English works the same in both migration modes. A legacy
record with no `en` overlay exposes its existing base English text. An explicit
`en` entry with `draft` or `withdrawn` suppresses that implicit English
version. That suppression lasts only while a compatible consumer enforces the
overlay or an approved corrected source removes the English from the legacy
base; deleting the sidecar alone restores implicit base English. An explicit
`en` `ready` entry supplies the English fields and is
validated normally. Missing `id` never falls back through an implicit base
version. `id-required` adds the Indonesian readiness requirement below; it
does not withdraw or hide implicit legacy English. When a requested locale is
unavailable, an available locale may be shown with a client indication;
actual availability must remain distinguishable from fallback for SEO.

### Withdrawal and public release output

Locale status controls what future bilingual releases publish. It cannot
erase text already stored in the source repository, Git history, existing
release folders, Pages snapshots, or caches.

When `content/localizations.json` is present, a compatible preparer must keep
explicitly `draft` or `withdrawn` locale text out of every generated public
file. It must either omit raw base copies (`content.json` and included article
Markdown) from its output or write a filtered projection that removes those
locale strings and bodies. Apply the same exclusion to `build-content.json`,
each `locales/<locale>/build-content.json`, `availability.json`,
`manifest.json` entries, routes, hashed assets and media files, and any
generated cache, index, staging bundle, or preview. Do not copy an asset or
derived file used only by an excluded locale, and keep internal authoring
caches outside public output.

Withdrawal does not remove legacy text from public history.
`content/content.json` and `content/articles/` are public source, and existing
`releases/<sha>/` folders, public branches, Pages builds, and Git history keep
their copies. This contract promises no retroactive erasure or privacy. If a
text must stay out of public view, do not keep it in the shared legacy base or
in public history; removing it from those places is a separate change that
this contract does not authorize.

Acceptance scenario for explicit withdrawal: prepare a fixture with a ready
Indonesian locale and an explicit English `withdrawn` entry. Inspect every file
in the release output, including all projections, availability metadata,
manifests, raw copies, assets, and generated caches. No withdrawn English
string, body, or derived copy may appear. Existing repository files and
historical release folders must remain unchanged.

Withdrawal then rollback regression scenario: start with a fixture that
combines a ready Indonesian locale with explicit English `draft` and
`withdrawn` entries suppressing English still present in the legacy base.
Preparation omits that English from every release output file. Roll back by
removing `content/localizations.json` and localized article directories. The
rollback is valid only if a compatible deployment retains the draft or
withdrawal status and enforces it, or an approved corrected source removes the
affected English from the legacy base before the sidecar goes away. Re-inspect
every generated release file. If either the draft or withdrawn English returns
as implicit legacy English, rollback regressed and must be rejected.

### Allowed localized fields and edge cases

Strings are nonempty when a locale is ready unless noted otherwise. Draft and
withdrawn fields may be incomplete or empty, but their field names and types
still have to match this schema. Unknown fields fail. Ready locales require
every field in their row except `whatsappMessage`, which is required only when
the base WhatsApp object exists.

| kind | entry id | required fields |
| --- | --- | --- |
| `profile` | `main`, section `roles` | `roles: string[]` |
| `profile` | `main`, section `hook` | `hook: string` |
| `profile` | `main`, section `about` | `about: string` |
| `profile` | `main`, section `portrait` | `media` |
| `profile` | `main`, section `resume` | `resume: { key, mediaType: "application/pdf", language: "id" \| "en" }` |
| `contact` | `main` | `heading`, `description`, and `whatsappMessage` when base `contact.whatsapp` exists |
| `experience` | existing id, section `role` | `role: string` |
| `experience` | existing id, section `contributions` | `contributions: string[]` |
| `project` | existing project slug | `title`, `typeLabel`, `summary`, `overview`, `role`, `contributions`, `media` |
| `category` | existing category slug | `name` |
| `skill` | existing derived identity | `name`, `description` |
| `technologyGroup` | existing derived identity | `name` |
| `article` | existing article slug | `title`, `summary`, `media`, plus body at the fixed path |

The base owns profile `name`, socials, phone, email, organization, dates,
technology identifiers, URLs, media order, article relations, and archive
order. Contact translations never duplicate the shared number or email.
`technologyIds` remain in the base. Article locales use body-only Markdown at
`localizations/articles/<slug>/<locale>.md`, with no frontmatter and no
relationship fields.

Null and empty edge cases:

- `portrait` may be `null` in the base. When it is `null`, omit the `portrait`
  section and do not require a localized locale; the projection keeps
  `portrait: null`. An overlay for an omitted portrait section fails
  validation. When a portrait exists, ready `media` covers its shared key with
  nonempty `alt`.
- `resume` may be `null` in the base. When it is `null`, omit the `resume`
  section and do not require a localized locale; the projection keeps
  `resume: null`. An overlay for an omitted resume section fails validation.
  When a CV exists, ready `resume` declares the asset `key`, PDF `mediaType`,
  and document `language` (`id` or `en`). The key may be the shared key or a
  localized override asset. The client output type `PublishedContent` v1 stores
  only `key` and `mediaType`, so document language belongs in separate
  availability metadata; implicit legacy English CV has no declared language
  in the base and must not receive an invented one.
- Contact `whatsapp` may be `null` in the base. A ready contact always supplies
  `heading` and `description`. It supplies `whatsappMessage` only when the
  shared WhatsApp object exists; when `contact.whatsapp` is `null`, omit
  `whatsappMessage` and reject it if supplied. The projection keeps
  `whatsapp: null` and does not emit a CTA or synthesize a number/message.
  `email` is optional and may be `null` in the base; overlays never supply it.
- Arrays may be empty in the base and in `PublishedContent` v1. For localized
  ready `roles` and `contributions`, an empty array is valid only when the
  corresponding shared base array is empty; otherwise the localized values
  are nonempty and contain nonempty strings. An empty media map is valid when
  the record displays no images.
- Media entries are keyed by the original shared media key even when a locale
  overrides the asset. Each entry has nonempty `alt` and a `caption` that is a
  string (including empty) or `null`. Keep a base `null` caption as `null`, and
  use an empty string when the base caption is empty or omitted, unless
  approved copy supplies text. An optional `key` overrides the shared asset for
  that locale. An optional `webpKey` may override the alternate asset or be
  `null` to drop it. Validate and copy every override key and `webpKey` as an
  image. If a locale overrides `key` without specifying `webpKey`, do not pair
  the localized image with the shared base `webpKey`; drop the inherited
  alternate. If `key` is not overridden, inherit the shared `webpKey` when no
  locale `webpKey` is supplied.
  `fields.media` covers every shared media entry on that record; current legacy
  articles have no separate media object, so `{}` is normal while inline body
  images are validated from the Markdown body.

Draft and withdrawn fields still reject wrong types and unknown keys, but may
be incomplete and do not need ready-only fields. A ready locale with missing
fields, empty required strings, missing assets, missing relationships, invalid
paths, or invalid Markdown fails release. Draft and withdrawn locales do not
block release otherwise, and their values and bodies must be absent from every
public output artifact.

### Identity enforcement before filtering

The release validation order must keep shared identities stable:

1. Parse and validate the full legacy base source and assets, including every
   article date, relation, media key, and base identity, before applying the
   publication cutoff or locale status filters.
2. Parse overlays and enforce every `(kind, id, section)` against the full
   unfiltered base identities before filtering records. Unknown IDs, duplicate
   identities, repeated sections, derived-identity collisions, and unknown
   fields fail even for draft or withdrawn entries. Entries for future-dated
   articles still have to match base identities.
3. Validate field shapes for all locales. Validate ready locales in full and
   fail release on any ready error; draft and withdrawn locales keep their
   incomplete values but are excluded from public output.
4. In `id-required` mode, determine the base records public at the cutoff
   before locale selection, then require an approved complete Indonesian ready
   version for every published record: each applicable shared profile section,
   contact, experience section, category, project, skill, `technologyGroup`,
   and article. Omit the `portrait` and `resume` profile sections from this
   readiness requirement when their base values are `null`; never require
   localized content for a missing portrait or CV. Missing, draft, or
   withdrawn Indonesian fails for applicable records; fallback or filtering
   must not drop that record. English readiness is optional, and implicit
   legacy English still applies as described above.
5. Apply cutoff and availability selection only after identities and required
   readiness are enforced, then build public projections. Never drop an
   unknown overlay ID or an incomplete ready locale merely because the record
   would later be filtered out. If a retained article references a project or
   category omitted by locale selection, fail release. Do not remove the
   reference or rewrite shared relationship fields to make the projection
   pass. Validate every generated projection, including each locale projection
   and the default projection, with PublishedContent relation validation
   before writing output.

Localized Markdown bodies use the same `assets/` reference rule and asset root
as legacy articles. They reject traversal, absolute or remote image paths,
queries, fragments, backslashes, percents, and invalid asset formats. Raw HTML
is not passed through, unsafe links are sanitized as in the legacy renderer,
and image `alt` must be nonempty for a ready localized article. The current
legacy preparer keeps its existing empty-alt behavior for compatibility.

### Editorial records outside the release

Review flags and unapproved drafts stay in an ignored local workspace such as
`drafts/126/`, outside `content/` and every release artifact. Setting or
clearing a review flag never changes locale status, readiness, or release
eligibility. `.gitignore` prevents accidental staging only, not access:
public branches, GitHub Pages sources, and release history are public. Do not
force-add or commit review records or unapproved drafts, and publish nothing
without owner approval under the existing SOP.

`drafts/126/dev-source/` is an ignored development copy of the current base
plus the draft overlay, with `provenance: "fixture"`. It is for local client
development, not release input.

## Deferred client bundle and integration (not agreed)

Client output and integration are deferred and are not part of source
contract v1. No client agreement is claimed for the bundle shape, availability
metadata, fallback semantics, default locale, locale selection, SEO
signaling, or client routes. The sketch below is one option to limit client
schema change, not a frozen handoff. #125 and client work own those decisions.

Keep the single-language output compatible. When `content/localizations.json`
is absent, the existing `content:prepare` behavior and `build-content.json`
shape must remain unchanged, and the current client must still build and serve
that source. When bilingual source is present, a compatible preparer should
emit per-locale `PublishedContent` v1 projections plus separate availability
metadata in the release output, for example:

```text
<out>/
  build-content.json          # existing single-language entry point
  locales/
    id/build-content.json     # sketch: PublishedContent v1 projection
    en/build-content.json     # sketch: PublishedContent v1 projection
  availability.json           # sketch: separate metadata
  assets/<hash>/<name>        # shared and localized asset files
```

Each locale projection is a complete object accepted by the existing
`PublishedContent` v1 validator after asset path transformation. It contains
only public, ready or implicitly exposed legacy content; no draft, withdrawn,
review, or authoring fields. Shared fields, dates, order, and relationships
match across projections. Profile and experience resolve each section
independently; projects and articles resolve one complete locale per entry.
If a requested locale is unavailable, the projection may contain the selected
available fallback content, while `availability.json` records actual
availability and fallback use so the client can mark fallback and keep SEO
signals separate. A record with no available locale is omitted only when no
retained article references it; otherwise release fails as required under
"Identity enforcement before filtering". Fallback selection and metadata field
names are deferred and open.

Available CV language and any locale-level availability belong in the separate
metadata, not in `PublishedContent` v1. The client must not treat metadata as
approval unless status is `ready`. Exact output paths, whether
`build-content.json` becomes a default-locale projection, and the format
version of any combined bundle are deferred and open. A consumer that reads
only `build-content.json` does not read overlays or projections. New client
code must validate every projection and implement content selection before
bilingual source is published.

## Deployment, compatibility, and migration order

1. Keep `content/content.json` and legacy articles unchanged while drafting.
   Prepare both languages for review outside `content/`, prioritizing profile
   and home content, then projects and articles. Obtain owner approval for
   content and the push destination under the SOP.
2. Implement and test the deferred client bundle, preparer, projections,
   availability metadata, and client against legacy and bilingual fixtures
   once that integration is agreed. Cover an old client with new source, a new
   client with old source, readiness, implicit versus explicit English,
   withdrawal, validation, null and empty fields, localized asset overrides
   and `webpKey`, Markdown, relationships, ID enforcement before filtering,
   withdrawal inspection of every generated release file, public filtering,
   and withdrawal then rollback. An old client with bilingual source ignores
   overlays and can keep showing base English, so it is not bilingual support.
3. Deploy a compatible preparer and client before publishing bilingual source,
   then verify the release path with the existing workflow checks. A legacy
   preparer that ignores overlays is not bilingual support, and an old client
   may keep showing base English even after an explicit English draft or
   withdrawal is added. Do not rely on those statuses to hide the legacy
   English version until the consumer honors them. The preparer must also omit
   raw base copies or filter them as described above; otherwise withdrawal
   hides text from projections while raw files still publish it.
4. During migration use `migration: "legacy"`. Switch to `id-required` only
   after every published record has an approved complete Indonesian version
   and both validator and client enforce the rule. Only applicable profile
   sections count, so a record with a `null` portrait or resume needs no
   overlay for that section. Implicit legacy English remains available in
   both modes unless an explicit English `draft` or `withdrawn` entry
   suppresses it. This switch is an explicit migration endpoint, not a
   date-based automatic change.
5. Roll back without reactivating withdrawn or draft English. Removing
   `content/localizations.json` and localized article directories is safe only
   when no explicit English `draft` or `withdrawn` entry is needed to suppress
   English still present in the legacy base. Otherwise retain that draft or
   withdrawal status through a compatible deployment that continues to enforce
   it, or publish an approved corrected source that removes the affected
   English from the legacy base before removing the sidecar. Keep unrelated
   legacy base content and existing release artifacts unchanged. No production
   deployment or change to existing release artifacts is authorized by source
   contract v1. Review, publication, and release verification follow the
   existing owner approval SOP.
