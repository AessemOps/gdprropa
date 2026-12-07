# AGENTS.md — gdprropa (upstream mirror)

Agent development guide for this repository. Read it before changing anything.

## 1. Project overview

- **What:** GLPI plugin implementing GDPR Records of Processing Activities
  (article 30): processing records, nested dictionaries (personal data
  categories, data subjects, legal bases, security measures), retention,
  contracts, software links, per-entity controller info, a dashboard widget
  and PDF output. Based on the earlier "DPO Register" plugin by Karhel Tmarr.
- **Plugin key:** `gdprropa` — installs as `plugins/gdprropa`.
- **This is the vanilla upstream checkout**, not GROUPIT's deployed fork. It
  tracks `origin` = `https://github.com/yild/gdprropa.git` (with a `fork`
  remote at `https://github.com/AessemOps/gdprropa.git`, which carries an
  unmerged `glpi11-support` branch). The repository root **is** the plugin
  (no `plugins/` wrapper directory, no dev tooling at the root).
- **The sibling repo `../rgpd-plugin` is the one actually deployed/maintained
  in-house**: same plugin key `gdprropa`, but a customized fork with full
  dev/CI tooling (Docker dev stack, Playwright E2E, GitLab CI, `AGENTS.md`,
  `HANDOFF.md`). Treat this repo primarily as an upstream reference to diff
  against, not as the source of truth for what is installed on production
  GLPI. If you are asked to change plugin behavior for GROUPIT, check first
  whether the change belongs in `../rgpd-plugin` instead.
- **Namespace:** `GlpiPlugin\Gdprropa` (modern GLPI 10+ style; `setup.php` and
  `hook.php` stay un-namespaced as GLPI's bootstrap contract requires, but
  `use` the namespaced classes).
- **Version:** `1.0.3` (`GDPRROPA_PLUGIN_VERSION` in `setup.php`); HEAD is 2
  commits ahead of the `1.0.3` tag (readme/locale-only commits).
- **GLPI compatibility declared:** `>= 10.0.0, < 10.99.99`
  (`GDPRROPA_PLUGIN_MIN_GLPI_VERSION` / `..._MAX_GLPI_VERSION` in
  `setup.php`). This is **older** than the GLPI 12 line the other GROUPIT
  plugins target — do not assume GLPI 12 compatibility without checking.
- **CSRF:** `$PLUGIN_HOOKS['csrf_compliant']['gdprropa'] = true` — relies on
  GLPI core CSRF middleware; `front/*.form.php` / `ajax/*.php` do not do
  their own token checks.

### Layout

```
ajax/     4 small AJAX endpoints: dropdown + validation helpers for forms
front/    ~20 front controllers: CRUD/list pages for Record and its
          relations (contract, data subjects, legal basis, personal data
          category, retention, security measure, software), plus config,
          controllerinfo, createpdf, personaldatacategory, legalbasisact,
          securitymeasure
inc/      18 classes (namespace GlpiPlugin\Gdprropa): Config, ControllerInfo,
          CreatePDFBase/CreatePDF, DataSubjectsCategory, LegalBasisAct, Menu,
          PersonalDataCategory, Profile, Record + its Record_* join classes,
          SecurityMeasure
hook.php  install/uninstall/upgrade: creates/drops ~12 glpi_plugin_gdprropa_*
          tables
locales/  gettext: en_GB, pl_PL (.po/.mo) + messages.pot template
images/   plugin logo
setup.php plugin bootstrap/registration (see version/compat above)
plugin.xml  Marketplace metadata
README.md   user/installation documentation
```

## 2. Dev environment

**There is none.** This repository has no `package.json`, `composer.json`,
`phpunit.xml`, `.gitlab-ci.yml`, `Dockerfile`/`docker-compose`, `tests/` or
`e2e/` directory, and no lint/static-analysis config (`phpcs.xml`,
`phpstan.neon`, `.semgrep`). There is no automated way to spin up GLPI and
install this plugin from this repo alone.

If you need to run or test this plugin, use the sibling `../rgpd-plugin`
repo's Docker dev stack (`cd ../rgpd-plugin/dev && docker compose up -d`)
after confirming the change applies to that fork too — do not invent new dev
tooling in this upstream-mirror repo.

## 3. Install / enable / reset

No scripted install/CI exists here. Manual install against a real GLPI
instance (GLPI 10.x per the declared compatibility):

```bash
cp -r . /path/to/glpi/plugins/gdprropa
```

then enable it from Setup > Plugins in the GLPI UI (or
`php bin/console plugin:install/activate gdprropa` on GLPI versions that
have the console). There is no scripted uninstall/reset either — use the
GLPI UI's Uninstall action, which runs `plugin_gdprropa_uninstall()` in
`hook.php`.

## 4. Lint and unit tests

None configured. At minimum, PHP-lint any changed file before committing:

```bash
docker run --rm -v "$PWD":/app -w /app php:8.1-cli \
  sh -c 'for f in $(find . -name "*.php"); do php -l "$f"; done'
```

(PHP 8.1 chosen to stay close to the GLPI 10.x line this plugin targets; bump
if you confirm a newer PHP floor.)

## 5. Playwright E2E

None exists in this repo. Do not add one here — if GROUPIT needs E2E
coverage for this plugin, it belongs in `../rgpd-plugin`.

## 6. Security notes (read before touching `inc/`)

A survey of this repo found several places that build SQL by **string
concatenation** instead of GLPI's `$DB->request([...])` array/builder syntax
(which parameterizes values). Treat these as technical debt to fix opportunistically, not as something to copy into new code:

- `inc/record_contract.class.php` (~L420-459): query string built from
  `implode()`-joined contract types / entity ID lists.
- `inc/securitymeasure.class.php` (~L215-244) and
  `inc/personaldatacategory.class.php` (~L215-241): entity ID lists
  concatenated directly into an `IN (...)` clause.
- `inc/record_personaldatacategory.class.php` (~L256-259): a record ID
  concatenated directly into a `WHERE` clause.
- `inc/profile.class.php` (~L267-272): `$_SESSION['glpiactiveprofile']['id']`
  interpolated directly into a SQL string passed to `$DB->request()`.

These values generally originate from internal entity-tree helpers, session
state, or already-validated IDs rather than raw `$_GET`/`$_POST`, but the
pattern is inconsistent with the rest of the codebase (which elsewhere
correctly uses `$DB->request([...])`, e.g. `inc/record.class.php` L535). If
you touch one of these methods, prefer migrating it to the array/builder
syntax rather than extending the string-concatenation pattern. No `eval()`,
no dynamic `include`/`require` from user input, and no shell execution exist
anywhere in this repo.

## 7. Skills policy

| Task type | Skill(s) |
| --- | --- |
| PHP code | `php-pro` |
| Shell scripts | `bash-pro` |
| OS / system administration | `linux-shell-scripting` |
| Kilo config | `kilo-config` |

No Docker/CI/frontend-build skill applies: this repo has none of that
tooling (see §2).

## 8. GLPI gotchas

- Targets GLPI **10.x** (`< 10.99.99`), not GLPI 12 like the other GROUPIT
  plugins — do not port GLPI 12-only APIs here without first checking the
  declared compatibility range in `setup.php`.
- `setup.php` has a TODO noting that plugin constants were kept out of the
  `Config` class because GLPI 10.0.11 "can't find [a] specific class when
  using namespaces" — a known historical GLPI 10 quirk, not a bug to "fix"
  casually.
- `hook.php` has a commented-out `//namespace GlpiPlugin\Gdprropa;` line,
  consistent with the namespace-loading issue above; leave it as-is unless
  you've verified the fix against the target GLPI version.
- Rights are gated on `Session::haveRight('plugin_gdprropa_record', READ)`
  for the menu entry and on `UPDATE` for the config page.

## 9. Git conventions

- Remotes: `origin` = `https://github.com/yild/gdprropa.git` (upstream),
  `fork` = `https://github.com/AessemOps/gdprropa.git`. Branch `master`.
- This is a third-party upstream checkout: prefer sending fixes upstream (or
  to the `fork` remote) over silently diverging, unless the change is
  GROUPIT-specific — in that case it belongs in `../rgpd-plugin`, not here.
- Never commit secrets or local build artifacts.

## 10. CI pipeline

None exists (see §2). There is nothing to run locally beyond the PHP lint in
§4.

## 11. Documentation in GLPI (knowledge base, via MCP)

- User-facing documentation for the `gdprropa` plugin lives in GLPI's
  knowledge base, kept in sync via the GLPI MCP server (`glpi_get_kb_article`
  / `glpi_create_kb_article` / `glpi_update_kb_article`), not only in this
  repo's `README.md`.
- **Location (KB path):** `GROUPIT > GLPI > Plugins > Custom > gdprropa
  (GDPR Records of Processing Activities)` — article id `91` already exists
  as a placeholder; update it in place with `glpi_update_kb_article`, do not
  create a second article.
- **Shared with `../rgpd-plugin`:** both repos install the same plugin key
  (`gdprropa`) and there is **one** KB article for both. Document the plugin
  as it is actually deployed — i.e. based on `../rgpd-plugin` (GROUPIT's
  fork), not this upstream mirror — and only mention upstream-only
  differences (like unmerged GLPI 11 support) explicitly, rather than
  duplicating the article.
- **When to update it:** whenever the deployed behavior changes in a
  user-visible way (new feature, install/config step, breaking change,
  security-relevant behavior), and at every release of `../rgpd-plugin`.
- **Caveat — Markdown vs HTML:** GLPI knowledge base article bodies are
  stored and rendered as **HTML**, not Markdown. This repo's docs
  (`README.md`, `AGENTS.md`) are Markdown. Never paste raw Markdown into the
  `content` passed to `glpi_create_kb_article` / `glpi_update_kb_article` —
  convert headings, lists, code and bold text to real HTML (`<h2>`,
  `<ul><li>`, `<code>`/`<pre>`, `<strong>`) first, or the article will show
  literal `#`, `**`, backticks and `-` instead of formatted text.
