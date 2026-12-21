# json-dotenv

## Coding style and validation

- Keep fixed routes, schemas, enum choices, limits and patterns in named constants. In Python use `UPPER_CASE` for module constants and `_UPPER_CASE` for private ones.
- Centralize each identifier grammar, compile fixed regexes once and validate the entire identifier. Preserve existing selector semantics.
- Write technical error messages in English and expose stable machine-readable error codes. Keep localized user-facing text in the presentation layer.

## Shared component placement

- Before adding a dependency, implementing a local component or preparing a
  release, inspect the current capabilities of DWho, HTTPdis and Sonicprobe and
  reuse applicable functionality.
- For a new generic capability, assess whether it belongs in one of these shared
  libraries and record the placement decision in the contribution. Keep
  product-specific business rules in this repository.
- When a shared-library change is needed, validate it in its own repository
  against its contracts, supported versions and existing consumers. Then update
  this project's dependency and verify the integration before delivery. Follow
  each repository's release procedures and existing authorization scope.

## Test discovery and execution

- Verify the actual runner and every discovery root before adding or changing
  tests. A green command does not prove that all test declarations were loaded.
  Do not put standalone pytest functions into a suite run only by unittest.
- Check that every test declaration is actually collected by the declared runner,
  with the same interpreter/environment as the tests, before relying on a green
  run.
- Reject empty suites, import/collection errors, duplicate definitions and
  declarations omitted by the runner. Keep test helpers out of the `test*`
  namespace. Explain intentional skips and separate integration prerequisites;
  never hide failures with `continue-on-error` or `|| true`.
- Run the normal test command after the collection check. Report
  collected/executed/skipped counts and investigate unexpected changes;
  collection alone is not a passing test run.
- Check test paths, naming patterns, selection filters and CI commands together.
  A new test directory or non-Python test harness needs an explicit CI entry.
- Preserve supported interpreter matrices. Changing runners requires an explicit
  decision and collection parity.

Current project runner: `unittest` for `tests`
(`python -m unittest discover -s tests -v`, as in `.github/workflows/ci.yml`).

## Separate user and contributor documentation

- Maintain two distinct entry points and tables of contents: user documentation
  for installation, configuration, operation, public APIs and troubleshooting;
  contributor documentation for architecture, internals, tests, benchmarks,
  release engineering and development plans.
- Keep README and package descriptions focused on users. Link to the contributor
  guide instead of embedding maintainer procedures. Library API examples belong
  in the user guide when they are needed to integrate the library.
- Keep registry publishing, CI setup, repository secrets and maintainer account
  configuration out of user guides, website manuals and package descriptions.
  Never include credential values or private infrastructure evidence in either guide.
- Put implementation reviews and acceptance records under the contributor
  navigation. Preserve user-facing compatibility limits, migration instructions,
  security requirements and failure semantics in the user documentation.
- Apply this separation to generated documentation and FR/EN website content.
  Update source content and generators together; do not patch only generated HTML.
- Before delivery, inspect both entry points, check links and build documentation
  with warnings treated as errors where supported. Review README/package text and
  the deployed manual for accidental maintainer content. Preserve private-project
  visibility and existing review/publication approval requirements.

## Development, qualification and release

- Keep merging, building a release candidate, operational qualification and
  stable publication as separate steps. A merge never authorizes a publication
  or a deployment.
- Merge authorized development PRs under the "Merging authorized work"
  policy below. Operational qualification, where the project defines one, protects
  stable publication; it does not gate ordinary merges.
- Publish release candidates (`X.Y.ZrcN` or the platform's pre-release
  equivalent) from the exact tested CI artifacts, never rebuilt, and only to
  pre-release channels. Publishing a candidate requires applicable explicit owner authorization;
  an automatic merge alone does not grant it.
- Bind every qualification result to the digest of the exact candidate artifact.
  Never fabricate, hand-edit or reuse evidence produced for a different artifact.
- Publish a stable release only from a reviewed final build that is equivalent to
  the qualified candidate except for its version identity, after the required
  checks pass. Never overwrite tags, releases or registry versions.
- In CI, read release versions from the project metadata; do not hard-code them
  for each release.
- Server operations go through the closed commands of `decryptus/deploy`
  (application deployment) and `decryptus/si` (system maintenance). Application and
  website repositories build and test artifacts; they do not administer servers or
  hold server credentials.

- infra-console ne sert que lorsque l'administrateur doit intervenir lui-même dans la
  console (décision du 2 décembre 2026) : saisir un secret sans écho, répondre à une invite
  (phrase de passe, confirmation) ou valider une opération importante (sécurité, système,
  action de production irréversible). Dans ces cas seulement, livrer un lot fusionné dans
  decryptus/si (`batches/AAAA-MM-JJ-sujet.yaml`, voir docs/CONSOLE.md) qui appelle des
  scripts relus ; jamais de commandes à copier-coller.
- Tout le reste (mise à jour de code, déploiement, relance d'un service, lecture d'état),
  l'assistant le fait lui-même avec les workflows qu'il peut lancer (`gh workflow run`, entrée
  `author` à son nom) : il fusionne, déploie, vérifie et rend compte, sans demander de fusion
  ni de lot à l'administrateur. Si un composant n'a pas encore de workflow, proposer une seule
  fois le lot qui en crée un, pour ne plus dépendre de la console.
- Un secret n'apparaît jamais dans le chat, un lot, Git ou les logs.

## Complete delivery and release synchronization

- Treat every delivery as a consistency check across the roadmap, PyPI packages,
  Docker Hub images and registry descriptions, repository/user/contributor
  documentation, demos, and existing product websites. Update every affected
  surface; a merged PR alone does not establish a completed delivery.
- Reconcile roadmap items with actual implementation and verified delivery.
  Distinguish planned, implemented, validated and published/deployed work; keep
  remaining limits and next steps explicit. Do not leave completed releases
  listed as pending or mark unverified work complete.
- For a release, publish the validated packages and images through the existing
  release gates, verify their versions/artifacts in the registries, and align
  installation commands, Compose examples, release notes and supported versions.
  Never overwrite an immutable published version to update its contents.
- Update affected documentation in every maintained language, including README,
  guides, examples, screenshots and diagrams. Keep user and contributor material
  separate and regenerate derived assets from the accepted source.
- Update existing demos and websites when affected, including source/image pins,
  visible versions, shared captures and release metadata. Validate the deployed
  result, links and relevant desktop/mobile flows; preserve private/public
  boundaries, credentials, data and the existing approval scope.
- Inspect applicability on every change. A documentation-only change does not
  require an artificial package/image release; a project without a registry,
  demo or website does not require inventing one. Record why a surface is
  unchanged, not applicable, blocked or explicitly deferred.
- Complete the authorized delivery work before reporting success. In the final
  handoff, distinguish merged code from registry publication and deployment,
  report checks performed, and list any required surface still not updated with
  its concrete blocker. Never imply that a planned publication already happened.

## Deliverable and deployment contents

- Every deliverable and deployment ships only what the product needs to install,
  run and meet its legal obligations. This covers source tarballs and sdists,
  wheels, Docker images, Debian packages, GitHub release assets, browser
  extensions, mobile packages (APK/AAB/IPA), Claude skills and plugins, ChatGPT
  apps and instructions, and published websites.
- Never ship repository or maintainer material: `AGENTS.md`, `CLAUDE.md` and
  other agent instructions, roadmaps, contribution guides, reviews and acceptance
  records, CI configuration (`.github/`), tests and fixtures, development
  scripts, Dockerfiles and build tooling, editor/VCS files, local configuration,
  secrets or credentials.
- Keep what is required: runtime code and assets, the default configuration and
  examples the product loads or documents for installation, `LICENSE` and
  required notices, and the README or metadata a registry needs to describe the
  package. Ship user documentation only in deliverables meant to carry it.
- Select contents with explicit allow-lists: a `.dockerignore` starting with `*`,
  a `MANIFEST.in` without broad `graft`, explicit package data, a dedicated build
  directory for sites and plugins, and `export-ignore` in `.gitattributes` for
  GitHub source archives. Never publish a repository root or `COPY . .` into a
  final image.
- Before each release or deployment, list the actual artifact contents (sdist and
  wheel listings, image filesystem, archive listing, deployed URLs) and remove
  any non-essential file before publishing. Report this check in the handoff.

## Configuration file format

- Prefer YAML (`.yaml` / `.yml`) over JSON for project configuration files: it is
  easier to read, supports comments and produces clearer diffs.
- JSON remains acceptable when a tool or ecosystem requires it or does not support
  YAML (for example `package.json`, `tsconfig.json`, `composer.json`). Converting
  existing JSON files is not required.
- When a tool accepts both formats, use YAML for new configuration.
- In YAML, quote ambiguous scalars (`"yes"`, `"no"`, `"on"`, `"off"`, versions such
  as `"1.10"`) to avoid implicit type conversion.

## Commit authorship

Write every commit as `decryptus <decryptus@users.noreply.github.com>`, as both author and committer (run `git config user.name decryptus` and `git config user.email decryptus@users.noreply.github.com` before committing, including when rebasing). Do not add `Co-Authored-By` lines, session links or any mention of an assistant or tool in commit messages. Do not rewrite history already published on the default branch to fix older commits.

## Mobile and mobile web interfaces (where applicable)

- On native mobile apps and mobile web layouts, prefer compact icon buttons over
  text buttons. Use familiar, consistent icons; retain visible text when an icon
  alone would make the action ambiguous.
- Prefer a hamburger menu for navigation instead of a permanently visible row
  of text menu items. Keep clear labels inside the expanded menu.
- Prefer a small, consistent icon before the text of each hamburger-menu item;
  keep the text label visible and avoid redundant screen-reader announcements
  from decorative icons.
- Give icon buttons and the menu toggle localized accessible names
  (`aria-label` on the web or the platform equivalent). Expose the menu's
  expanded/collapsed state and preserve keyboard and screen-reader navigation.
- Preserve adequate touch targets, contrast and visible focus. Check the
  resulting buttons and menu at phone widths and with enlarged text.

## Merging authorized work

- Owner decision, November 30, 2026: for work the user requested or already
  authorized, review the final diff and merge once the required CI checks pass,
  without asking the user to say "merge" again. The agent performs the code review;
  a separate owner review is not required by these instructions.
- Verify checks against the current PR head. If a change legitimately has no CI
  checks, perform the relevant validation and merge without inventing a CI gate.
  Missing expected checks, pending or failed checks are not a passing result.
- Respect GitHub branch protections, required external reviews, merge queues and
  the repository's merge strategy. Never bypass them, dismiss a blocking review
  or disable checks to obtain a merge.
- Fix routine failures within the authorized scope and rerun affected checks.
  Ask for a decision only for an unresolved blocker, a scope change or a material
  risk that is not already covered by the user's authorization. Respect an
  explicit request to pause or to obtain approval before merging.
- After merging, report the PR/commit and validation result in the conversation;
  do not send an extra approval request for the completed merge.
- This permission covers merging only. Releases (including candidates), store
  submissions, deployments and infrastructure-batch execution remain subject to
  their existing authorization and qualification requirements. Reuse applicable
  authorization already given; do not request it again. An automatic merge is
  not a new authorization for these operations. Before merging, account for
  automatic publication/deployment triggers and obtain any missing authorization.

## English source language and translation gates (where applicable)

- English is the authoritative source language for interface messages, keys,
  message structure and interpolation parameters. Define new messages in the
  English catalog first. French and every other supported language override that
  base; English must never derive its keys or types from a translated catalog.
- Reuse the project's internationalization library. Keep translations in locale
  resources, including errors, progress messages, plurals and accessible names.
  Select the user's language independently of the source language. Preserve
  existing localized URLs, user preferences and untranslated operational data.
- English is the runtime fallback when a translation cannot be loaded. Validate
  the raw locale resources before fallback or merging, so this safety mechanism
  cannot hide missing translations in tests.
- In every existing CI for a localized interface, run a blocking translation
  check against the English source and every supported locale. Reject missing
  or unknown keys, empty/whitespace-only values, invalid message structures,
  missing required plural forms and mismatched interpolation parameters.
  Check referenced interface keys against the source catalog as well.
- Test the actual English fallback and locale override behavior. Prove the gate
  fails by removing a translation in a disposable test fixture. Warnings alone,
  ignored exit codes and checks that silently skip a supported locale are not
  sufficient. Keep the gate in the normal pull-request CI path.
- When adding a locale, register it with the runtime and the same completeness
  checks. Shared brand names and identical legitimate translations are allowed;
  copying English into a missing translation merely to pass CI is not a fix.
- Projects without localized interfaces do not need artificial catalogs or CI
  jobs. Apply this policy when such an interface is introduced.
