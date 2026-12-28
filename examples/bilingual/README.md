# Synthetic bilingual fixtures

Fixtures for the frozen source shape in `docs/bilingual-source-contract.md`.
They are not release input and not production content. Every source root here
uses `provenance: "fixture"`, so the current preparer accepts it only with
`--proof`. The current preparer and client do not read `localizations.json` or
localized article bodies, and this repository has no bilingual validation
script.

## Local paths

Run from the repository root. Each source root can be passed as `--source`
when testing a compatible consumer.

- `examples/bilingual/`: main fixture source. `content.json` holds shared data
  and legacy English, `localizations.json` holds overlays,
  `articles/shared-story.md` is the base article,
  `localizations/articles/shared-story/` holds body-only Markdown, and
  `assets/files/` holds the fixture portrait and PDF.
- `examples/bilingual/edge-cases/`: edge-case fixture source with its own
  `content.json`, `localizations.json`, `articles/`,
  `localizations/articles/`, and `assets/files/edge/`.
- `drafts/126/dev-source/`: ignored development snapshot for client work,
  built from the current base with 36 draft Indonesian overlays and
  `provenance: "fixture"`. See `drafts/126/dev-source/README.md`.

## Ready and draft cases

- Main fixture: `examples/bilingual/localizations.json` has 29 `ready`, 1
  `draft`, and 1 `withdrawn` locale entries. `id-only-project` has ready
  Indonesian and draft English. `withdrawn-project` has ready Indonesian and
  withdrawn English. `legacy-project` has no overlay, so it keeps implicit
  legacy English. `shared-story` has ready English and Indonesian article
  locales. Profile sections, contact, experience sections, skills, technology
  groups, and category `engineering` have ready Indonesian locales.
- Edge-case fixture: `examples/bilingual/edge-cases/localizations.json` has 7
  `ready` Indonesian locales and no `draft`, `withdrawn`, or explicit `en`
  entries. It covers missing portrait, resume, and WhatsApp, empty arrays and
  captions, media overrides, and localized Markdown.
- Draft-only snapshot: `drafts/126/dev-source/localizations.json` has 36
  `draft` Indonesian locales, no `en` locales, and no `ready` or `withdrawn`
  locales. Every translation there is unapproved.

## Main fixture details

`content.json` holds shared data and legacy English. `localizations.json`
holds overlays, and `localizations/articles/shared-story/` holds body-only
Markdown for one article. The legacy article in `articles/` keeps
shared frontmatter and the base body.

- `id-only-project` has a ready Indonesian locale and an explicit English
  `draft`, which suppresses implicit legacy English.
- `withdrawn-project` has a ready Indonesian locale and an explicit English
  `withdrawn`, which also suppresses implicit legacy English.
- `legacy-project` has no overlay and therefore uses implicit legacy English in
  both migration modes unless an explicit English `draft` or `withdrawn` entry
  suppresses it.
- `shared-story` has explicit ready English and Indonesian article locales at
  the fixed body paths.
- Profile and experience examples use separate section entries with their own
  locale readiness. The portrait entry covers localized `alt` text; the resume
  entry declares CV document language.
- Skill and technology-group entries use the derived legacy identity slugs
  frozen in source contract v1 from the English names in `content.json`. Those
  identities do not exist as IDs in legacy source, and a rename or collision
  mapping requires a new contract version.

## Edge-case fixture

`edge-cases/` covers the boundary cases from the contract without production
content.

- The profile has `portrait: null`, `resume: null`, `roles: []`,
  `contact.email: null`, and `contact.whatsapp: null`. The overlay omits the
  portrait and resume sections, mirroring the rule that `id-required` does not
  require locale readiness for missing profile sections. It mirrors the empty
  roles array in a ready Indonesian section. The ready contact supplies only
  `heading` and `description`; `whatsappMessage` is omitted because base
  `whatsapp` is `null`, and supplying it would fail validation. The projection
  keeps `whatsapp: null` and emits no CTA or number.
- The experience and project arrays are empty in places: experience
  `contributions` and `technologyIds`, project `contributions` and
  `technologyIds`, and empty `skills`, `technologies`, and `technologyGroups`
  roots. Ready Indonesian contributions mirror the empty base arrays.
- `media-edge-project` has three gallery images. `files/edge/base-a.svg` has a
  base `webpKey`; its Indonesian locale overrides both `key` and `webpKey`, and
  uses `caption: null`. `files/edge/base-b.svg` has `caption: ""` and inherits
  the shared key. `files/edge/base-c.svg` has a base `webpKey` and a localized
  `key` override without `webpKey`, so the localized projection drops the
  inherited alternate. All override files exist under the shared
  `content/assets/` root.
- `image-path-story` has a legacy Markdown body with a valid `assets/` image
  reference, raw HTML that the renderer drops, and an unsafe link whose scheme
  the sanitizer strips. Its Indonesian overlay is body-only Markdown at
  `localizations/articles/image-path-story/id.md`, with a localized image
  `alt` and the same shared asset path. The English locale is omitted, so
  implicit legacy English stays available for that article in both migration
  modes. Article `fields.media` is `{}` because legacy articles have no
  separate media object;
  inline body images are validated from Markdown. Category `engineering` has a
  ready Indonesian name.

## Limitations

- The fixtures and `drafts/126/dev-source/` are local test inputs only. The
  current preparer and client ignore overlays and produce single-language
  output from `content.json`.
- No bilingual validator, client bundle, availability metadata, locale
  selection, fallback, route, or deployment exists or was tested here.
- Source contract v1 freezes only the source shape and identity rules. Client
  bundle and integration remain deferred and not agreed.
- No deployment, owner approval, or functional bilingual consumer is claimed.

Invalid cases belong in consumer tests rather than valid fixture files: unknown
or duplicate identities, repeated sections, derived skill/group collisions or
renames, unknown fields, `ready` locales with missing fields or empty required
strings, `whatsappMessage` when base `profile.contact.whatsapp` is `null`,
portrait or resume overlays when the base value is `null`, empty localized
arrays when the base array is nonempty, missing or unsafe assets, Markdown
images outside `assets/`, traversal or absolute image paths, and empty Markdown
`alt` in ready localized bodies. A retained article that references a project
or category omitted by locale selection must fail release instead of having
its `projectSlugs` or `categorySlug` rewritten. Every generated projection must
pass `PublishedContent` relation validation. Draft and withdrawn entries with
wrong field types or unknown fields must still fail schema validation, while
incomplete draft fields and bodies must stay out of public output.

## Regression scenarios for consumer tests

These scenarios use copies of the fixtures and leave `content/`, production,
and historical release files untouched. Tests must preserve the actual legacy
base files and `provenance: "fixture"`; do not rewrite provenance to
`published` or add fixture overlays to `content/`.

- Migration endpoint preserves English: copy the main fixture, add a ready
  Indonesian `legacy-project` overlay, and set `migration` to `id-required`.
  Preparation succeeds and `legacy-project` still exposes implicit legacy
  English because it has no explicit English overlay. `id-only-project` and
  `withdrawn-project` keep their English hidden through explicit `draft` and
  `withdrawn` entries. Remove the ready Indonesian overlay and release must
  fail under `id-required`.
- Null profile and contact: copy the edge-case fixture, add ready Indonesian
  overlays for its `hook` and `about` sections, and set `migration` to
  `id-required`. Preparation must succeed without portrait, resume, or
  `whatsappMessage` fields because the base portrait, resume, and WhatsApp
  object are `null`. The projection keeps all three `null` and emits no
  WhatsApp CTA or number. Adding `whatsappMessage` to the contact overlay must
  fail validation, and adding a portrait or resume overlay must also fail.
- Explicit withdrawal inspection: prepare a fixture with ready Indonesian and
  an explicit English `withdrawn` entry. Inspect every generated release file,
  including projections, `availability.json`, manifests, raw copies, assets,
  and caches. No withdrawn English string, body, or derived copy may appear.
  The legacy base files, public history, and existing release folders remain
  unchanged.
- Withdrawal then rollback: copy the main fixture, prepare it with explicit
  English `draft` and `withdrawn` entries (`id-only-project` and
  `withdrawn-project`), and confirm English is absent from every release output
  file. Roll back by removing `localizations.json` and localized article
  directories. Rollback is valid only when a compatible deployment retains and
  enforces those statuses or an approved corrected base removes the affected
  English before the sidecar is removed. Inspect the rollback output and fail
  the test if either English record returns as implicit legacy English in a
  projection, raw copy, manifest, availability metadata, or cache.
- Broken article relation: when locale selection omits a project or category
  still referenced by a retained article, release must fail. Do not remove the
  reference or mutate shared relationship fields. All generated projections,
  including the default projection, must pass `PublishedContent` relation
  validation.
