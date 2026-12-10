# Changelog

All notable changes to Agent Project Kit are summarized here.

## Unreleased

- `MACHINE_PROFILES.md` "Guest Users On Compute Nodes": per-guest key-only
  accounts with no sudo, hub-only network share with `ProxyJump` to nodes the
  owner cannot re-share, stable private-network addresses, and the default
  priority (owner's jobs keep the full machine; guests `nice`, own `cold`
  folder, no `hot` cache).

## 8.9.0-extract-first-canary — 2026-11-26

- Extract-first is now a command and a hook, not only prose (field note
  2026-11-26: a TVCG citation check bypassed the cache through subagent briefs).
  `scripts/apk.py extract FILE.pdf [--pages]` (`apk_extract.py`) reuses a
  hash-matched cache or writes `<root>/extract/<stem>-<sha12>/` with `INDEX.md`
  and page-marked `text.md`, extends partial caches, and falls back to poppler
  `pdftotext` when PyMuPDF is absent. A Claude Code PreToolUse hook
  (`scripts/hooks/extract_first_hook.py`, settings in
  `templates/claude/extract-first-hook.settings.json`) denies raw PDF reads and
  text extraction for cached PDFs, including from subagents, and hints the
  command on a miss; page rendering is never blocked; opt out per project.
- `DATA_FLOW_POLICY.md` documents the extraction cache contract; `apk_doctor.py`
  reports the cache root, caches without `INDEX.md`, and stray roots.
- Delegation rule: subagent briefs that touch PDFs or citations include
  `prompts/snippets/EXTRACT_FIRST_BRIEF.md`.
- `scripts/discover_tools.py` records tool paths per Conda-family environment
  (`--write .ai/LOCAL_RESOURCES.md`); `AGENTS.md` requires it before declaring a
  tool missing.
- Claim-level citation audits are saved as evidence in the
  `templates/citation-audit.md` format and re-checked only where the source hash
  or citing sentence changed (academic overlay, paper review prompt).
- `check_prose_style.py --profile academic` reports self-diminishing wording and
  floating code labels as review candidates.
- Academic writing gains a Thai review draft workflow: translate the latest English
  manuscript fully into Thai to expose strengths, weaknesses, and drift hidden by
  the language barrier. The draft uses punch-line topic sentences (the opening
  paragraph leads to the problem statement), factual non-disparaging reporting with
  scope concerns kept in a separate review note, no undefined terms or ad hoc
  variables, accessible and content-verified citations, figure callouts, and English
  technical terms in parentheses at first use. Translating the reviewed draft back
  to English preserves its sentence structure, word choice, and logical order.
- Extended the chat-driven emphasis check to all academic topics: repeated local
  discussion or repair must not inflate minor details into central contributions,
  findings, or limitations, including in titles, abstracts, and conclusions.
- Iterative academic edits must not infer comparator priority from chat recency or
  frequency; dedicated sections require a substantive rationale or explicit author
  direction and must retain fair treatment of all comparators.
- Academic prose now checks for self-disparagement and biased comparator emphasis:
  report scope, limitations, and results factually, using consistent criteria and
  tone across methods while preserving evidence-supported differences.
- Academic prose now requires immediately meaningful experiment names and
  references to research questions by their substance. Configuration codes and
  research-question codes such as RQ1/RQ2 are forbidden in reader-facing articles,
  figures, tables, captions, and supplements; the document checklist checks this.
- Added `scripts/projects_sync.py` (`start`, `end`, `status`): session sync for
  clones kept outside synced folders. Fast-forwards or pushes only when safe,
  mirrors to a backup remote on the hub, copies non-Git files (`.ai/`,
  `.env.local`) to and from the hub, and reports uncommitted or diverged work.
  Settings come from the private node inventory (`projects_sync`). Documented
  in `MACHINE_PROFILES.md` "Session Sync Across Machines". Tests in
  `tests/test-projects-sync.py`.

## 8.8.0-git-storage-canary — 2026-11-08

- Git metadata is now forbidden in cloud-synced folders across every platform,
  not only WSL `/mnt/*` projects. APK updates default to `APK_GIT_ROOT` or a
  machine-local cache, reject explicit OneDrive/Dropbox/Google Drive/iCloud
  clone paths, and migrate the legacy `.ai/agent-project-kit-source/.git`
  layout only after a checksum-verified local metadata backup. The doctor flags
  an existing project-root `.git` under cloud storage; the new
  `migrate_git_out_of_cloud.py` previews by default and, with `--apply`, copies
  and verifies the full working tree before retiring only the cloud `.git`.

## 8.7.1-software-delivery-canary — 2026-11-08

- Add a conditional software delivery checklist and evidence-record template.
  Distributed tools and experimental CLI/UI/API wrappers must trace the
  installed entry point to the accepted engine, verify defaults and bounded
  output parity, and retain immutable experimental snapshots.
- Require established output formats with actual downstream-reader checks,
  separate progress diagnostics, and installed `--help`/`--version` checks
  without inputs, network, downloads, computation or result-file side effects.
- Include user-visible README, About, links and release titles/descriptions in
  software renaming checks, plus post-publication verification and explicit
  current/historical source records. Link the checklist from startup, software,
  implementation, research-delivery and coding-checklist paths.
- Resolve the native-Windows test source as a filesystem provider path when
  launched from a WSL UNC checkout.
- Keep project and machine state schemas unchanged.


## 8.7.0-compute-nodes-canary — 2026-11-01

- Added compute-node monitoring and dispatch: `scripts/compute_nodes.py`
  (`status [--watch]`, `pick`, `run`) reads a private, machine-local node
  inventory (`~/.config/agent-project-kit/compute-nodes.json` or
  `APK_COMPUTE_NODES`; template `templates/compute-nodes.example.json`) with
  CPU threads, RAM, GPU, and storage tiers per node. It probes nodes over SSH,
  including nodes reachable only through a hub (`via`, with
  `direct_from` for machines holding their own key), reports each node's
  channels to the `git` and `durable` tiers (GitHub access, cloud drives by
  path or rclone remote, rsync/rclone/gh), filters on them with `--needs`, checks live metered status, and picks the one with
  the most free threads. `MACHINE_PROFILES.md` "Compute Nodes And Dispatch"
  sets the rules; `egress` picks the unmetered GitHub node from an ordered
  list. Tests in `tests/test-compute-nodes.py`.
- Documented the OneDrive sync-stall fix from 2026-10-30: WSL2-created
  symlinks (including virtualenvs) and Thai names over 255 UTF-8 bytes. The fix
  is to find and remove the links with a saved manifest, then rename the
  over-long items from PowerShell 7. `MACHINE_PROFILES.md`,
  `DATA_FLOW_POLICY.md`, and both READMEs now cover it.

## 8.6.0-data-flow-canary — 2026-10-23

- Paper peer review now starts external reference verification with OpenAlex,
  records the lookup trail, then checks primary sources; unavailable or ambiguous
  lookups use a documented fallback without treating missing results as fabrication.
- Added `DATA_FLOW_POLICY.md` as the single rule set for storage and source
  ingestion: tiers (`git`, `durable` cloud drive, `hot` SSD, `cold` HDD,
  `scratch`), rebuild classes (R0 cheap, R1 costly, R2 judgment, final) that
  decide what may sync or commit, an extract-once pipeline with a token ladder,
  a PDF/image/DOCX/XLSX/PPTX playbook, and cloud-drive, Git, and metered-link
  rules. `AGENTS.md`, `MACHINE_PROFILES.md`, `ENVIRONMENT_POLICY.md`,
  `DOCUMENT_PRODUCTION_POLICY.md`, and `TOKEN_DISCIPLINE.md` now point to it
  instead of repeating rules; a new always-on `data-flow` policy and a STARTUP
  trigger route agents there. Templates gained tier/rebuild-class columns,
  `APK_CACHE_ROOT`, and a machine storage/network section.
- The context bundle now carries `related_markdown`: up to five pointers to
  project Markdown (evidence, reading caches, extraction indexes) that match
  the request, ranked by the new `scripts/md_index.py` with bilingual matching.
  A supplied source file finds its hash-keyed cache first. The index lives in
  `$APK_CACHE_ROOT` (default `~/.cache/agent-project-kit-cache`) and re-reads
  only changed files. Covered by `tests/test-md-index.py`.
- Prose style is now a shared core plus one genre overlay. The academic
  scientific-reporting gate and pre-pass moved verbatim from
  `prompts/24_PROSE_STYLE.md` into `prompts/prose-genres/academic.md`, so other
  prose no longer loads them. New overlays: `social.md` (author-voice edit
  levels and a risk gate for naming people, defamation, pile-ons, privacy),
  `exam.md` (stems, distractors, keys, rubrics, exam security), and `web.md`.
  The registry gains `prose_genres`; the router returns `prose_genre`, and
  naming a post, exam, or web copy attaches the prose gate. Exam vocabulary now
  routes to course material.
- Book Writing owns textbook prose through its own method, so book requests no
  longer attach the Prose Style gate (`WORKFLOW_ARCHITECTURE.md` updated).
  Thai routing follows the owner's rules: "หนังสือเรียน"/"ตำรา" is a textbook,
  "หนังสือ" alone is a document, "บทที่" means the textbook unless a paper,
  thesis, slides, or course material is named, and another book part beside a
  bare "หนังสือ" (คำนำ, บทนำ, สารบัญ, เล่ม) asks for clarification. "เขียนหนังสือ"
  is no longer a book phrase. Ties between pipelines that share a deliverable
  go to the one that lists it first, so letters route to Administrative
  Operations instead of Software. Paper-section requests (related work,
  บทคัดย่อ, "แก้ abstract") now route as papers.
- Fixes from an independent review: the Markdown index reads at most
  `$APK_MD_INDEX_READ_BUDGET` files per call (path matches first; `--build-all`
  on request), skips release-boundary private areas, and finds out-of-project
  extraction caches by hash. A named post or web copy now routes as its own
  deliverable (`social-post`, `web-copy`) instead of `analysis`/`code`, an exam
  routes to course material, and a genre named alongside a book, paper, slides,
  or policy asks which output is wanted. "บทที่" now outranks topic words such
  as นโยบาย. The checker flags whole-line bold sentences and, in the exam
  profile, allows bold only on negation words.
- Second and third review rounds: when a named genre and another output appear
  together, the one a production verb takes as its object is produced and the
  other is its topic or source ("Using this research paper, create exam
  questions" → exam, "เขียนบทที่ 3 เรื่องข้อสอบ" → book, "implement a quiz API"
  → code, "a formal letter about exam questions" → letter); if neither is
  verb-led the explicit output phrase or earlier mention wins, and if both are
  the router asks. Verbs live in `routing-rules.json` (`output_verbs`).
  Web copy and social posts belong to the general pipeline. Caches found by
  hash obey the private rules, and an exam's wholly bold question stem fails. Social posts belong to the
  general pipeline even when they mention a textbook. "บทที่" also outranks
  code mentioned in the chapter. The index splits its read budget (relevant
  files up to 40, others up to 5), keeps cache hashes for unread files, lists
  a cache once, and judges symlinks by their target. Whole bold lines without
  ending punctuation (most Thai) are reported for review instead of passing;
  bold FAQ questions count as titles. `DATA_FLOW_POLICY.md` now forbids
  symlinks in synced folders.
- Private reference maps: the context bundle lists `reference_maps`, the
  owner's map of which files in an earlier project to reuse for the routed
  pipeline (`$APK_REFERENCE_DIR` or `~/.config/agent-project-kit/references/`,
  `common.md` plus `<pipeline>.md`; template `templates/REFERENCE_MAP.md`).
  Paths only; the maps stay outside the package.
- Inside the kit's own source tree, the router treats every request as kit
  development (Software Development & Automation, no prose genre), so editing
  "the data flow policy" or "the paper review prompt" no longer routes to the
  policy or research pipelines. `selection_trace.self_hosted_kit` records it.
- Personal writing taste lives outside the package in private voice profiles
  (`$APK_VOICE_PROFILE_DIR` or `~/.config/agent-project-kit/voice/`, template
  `templates/VOICE_PROFILE.md`); the context bundle lists the ones it finds.
- `check_prose_style.py --profile` selects genre rules: social, exam, and web
  allow questions, exam allows bold negation, web and exam skip the colon rate,
  and scientific review phrases apply only to general and academic.
  Fixed false positives found on a real textbook chapter: bold labels in
  callouts and list items, whole-line bold titles, and image alt text.
- Added the `evidence-scaffold` method (`prompts/27_EVIDENCE_SCAFFOLD.md`,
  `templates/EVIDENCE_MAP.md`): evidence roles before search, gaps drive the
  next round, found/covers/supports judged separately, core and exploratory
  queues, and a synthesis boundary. The always-on `evidence-boundary` policy now
  keeps those three judgments separate and treats absence as unknown.
- Added `templates/pandoc-thai-a4/THAI_TYPESETTING.md`: Thai font coverage,
  math fonts, Thai inside math, polyglossia line-break hyphens, DOCX equations,
  figure fonts, and a per-build QA list, each marked verified/observed/check.

## 8.5.0-paper-peer-review-canary — 2026-10-16

- Added a peer-review stage for when the user is the paper's reviewer, distinct
  from thesis examination and the author's reviewer response. It protects
  manuscript confidentiality, checks venue AI policy, verifies citation/reference existence and claim support,
  title-problem-contribution alignment, current official venue requirements,
  article-type length limits, rendered figure readability and cross-references,
  variable/notation consistency, conclusion readability, and concise prose. The
  established prose-pattern gate may flag overly generic/AI-like language without
  claiming AI authorship. One large blocker that invalidates the central work and
  cannot be repaired through ordinary revision leads to a reject recommendation.
  Reviewer reports themselves now always load the existing prose-style quality
  gate and must state each major comment as a concise, evidence-located finding
  with its consequence and required action or author question.
  Working reviews remain in Thai until the user confirms they are ready to send;
  only then is the final report written in the venue-required language and form,
  with a second prose-style pass in the destination language.
  The technical gate now also checks definition clarity, mathematical correctness
  and assumptions, algorithm inputs/outputs/edge cases/complexity, numerical
  consistency across graphs and tables, and the provenance, tuning boundary, and
  sensitivity of experimental magic numbers.
  Engineering diagrams are now checked against the notation or standard actually
  used by the field, including symbols, connectors, flow direction, interfaces,
  legends, deviations, and traceability to definitions, equations, algorithms,
  experiment setup, and system components.

## 8.4.0-figure-extraction-canary — 2026-10-13

- Added `scripts/reference_extract/pdf_figures.py`, which extracts each figure
  from a reference PDF instead of the whole page. Crops are anchored on the
  caption (English and Thai labels, tables included), merge every panel, and
  are rendered at 300 dpi. A single embedded raster is also saved unresampled.
  Results go into a SHA-256-keyed cache with `manifest.json`, `INDEX.md`, and
  per-page overview images, so later sessions reuse crops. The cache also keeps
  review status and manual crops. Uncertain crops are flagged instead of
  silently trusted: missing caption, no graphics, prose overlap, scanned page,
  or a figure split across a page break. `AGENTS.md`, the
  document-production prompt, the book profile, and the pipeline templates now
  route figure extraction through it, and `tests/test-pdf-figures.py` covers the
  caption, panel, separator-rule, contents-page, rotation, and cache cases.

- Expanded the packaged reviewer-response workflow with a traceable rebuttal
  contract: complete verbatim comments, point-level dispositions, exact revision
  locators, evidence or reasoned justification, concise cross-references, and
  confidentiality/copyright checks. The bilingual router now recognizes common
  response-letter, rebuttal-letter, and Thai reviewer-response requests, with
  installed-payload and routing regressions.

## 8.3.0-scientific-prose-trust-canary — 2026-10-13

- Added an additive scientific-prose trust gate without removing or changing
  the established prose rules or numeric thresholds. Academic Methods must now
  distinguish research objects from internal artifacts, parameter provenance
  from scientific justification, reproducibility from validity, operational
  grouping from independent validation, and AI disclosure from methodological
  evidence. Reviewer-response and document checklists carry the same source and
  evidence boundaries.

- The prose checker now reports exact internal-process and method-deferral
  phrases such as `analysis cache`, `stored metrics`, and “its caption
  summarizes” as review-only candidates. These signals never affect the exit
  status and are explicitly not an AI-authorship detector. Regression coverage
  preserves the old gate and verifies the new non-failing behavior.

- Made documented Git cache updates work from a detached release-tag checkout
  by pulling `origin main` explicitly. POSIX examples now stop before running
  the installer when the Git update fails, and the PowerShell example checks
  Git's exit code before continuing.

## 8.2.0-reader-readiness-canary — 2026-09-29

- Added a checkpoint state action for saving objective, completed work,
  blockers, next steps, files, checks, decisions, and local resources before a
  pause or handoff. Requests to save state no longer route as resume work.

- Corrected software-document routing: a technical report for a software
  project is now owned by the software workflow, a lone mention of release no
  longer implies publication, and one declared project domain can act as a
  conservative prior when request vocabulary is otherwise inconclusive.
  Multiple declared domains remain explicit ambiguity rather than a guess.

- The doctor now reports stale installed snapshots and shared-runtime bindings
  inside the kit's own source checkout, closing a gap found during the
  self-host audit.

- Strengthened prose and book-writing guidance with a reader-readiness gate.
  Authors must identify a concrete reader, inventory prerequisites as confirmed,
  uncertain, or missing, check uncertain readiness, and provide a bridge plan.
  Books now require reader-facing pre-reading guidance and a prerequisite
  outline explaining why each foundation matters and where it will be used;
  degrees and instructor expertise cannot stand in for learner readiness.

## 8.1.0-workflow-architecture-canary — 2026-09-29

- Fixed the installed `check_release_boundary.py` crashing because an APK
  snapshot does not contain the source repository's `.gitignore`. The checker
  now keeps APK config/runtime lookup anchored to its installed location while
  resolving file candidates, ignore rules, dirty state, and history from the
  Git worktree in which it is invoked. A downstream-install regression test
  covers the snapshot layout. A repository with no `.gitignore` now receives
  a fail-closed diagnostic instead of a Python traceback.

- Added a thesis review stage. `prompts/25_THESIS_REVIEW.md` carries the review
  process from the thesis-review-prompt-pack: an intake gate, L1-L4 calibration,
  a section maturity gate, the ordered review sequence from title down to
  references, research-logic stress tests, a traceability table, a reference
  integrity gate, and a review state for the next round. The registry gains the
  `thesis-review` stage and `config/routing-rules.json` gains `thesis_documents`
  and `thesis_review_verbs`, combined with AND so that naming a thesis does not
  select the stage without a review verb. Examining a thesis now outranks the
  reviewer-response phrasing it shares, so answering a journal reviewer still
  routes to `04_PAPER_REVIEWER_RESPONSE.md`. The pack stays the upstream source;
  this is a distillation of its process, not a byte copy. The stage also covers
  a research report written for a course: `research report`, `term paper`,
  `รายงานวิจัย`, and `รายงานการวิจัย` are strong paper outputs, because the bare
  words `report` and `course` otherwise sent those requests to the
  administrative-operations and course-material routes. `dissertation`,
  `defense draft`, `ดุษฎีนิพนธ์`, `ปริญญานิพนธ์`, and `สารนิพนธ์` join the paper
  deliverable axis, which previously knew only `thesis` and `วิทยานิพนธ์`, so
  those phrasings could never reach the stage. The prompt judges coursework
  against the course brief instead of a venue.

- `route_task.py` and `context.py` accept `--file`, and classify from what a
  named document contains instead of from the request alone. A file is read
  only when the caller names it; nothing is scanned. `config/routing-rules.json`
  gains `document_signals`: the bilingual section headings that make a file a
  research document, the folder names and publication marks that say it is a
  reference or already published, and the two thresholds. A supplied document
  settles the deliverable, but never selects the review stage by itself, because
  structure cannot tell a draft from a finished paper, a published one, or
  someone else's: abstract, method, results, and references appear in all four.
  Instead the route carries `clarification_reasons`, so the agent asks what to
  do with the file, and `context.py` already exits 2 when clarification is
  needed. Reviewing then happens on a deliberate ask. The route also reports the
  sections found, the folder verdict, and the publication marks, so the decision
  can be audited.

- Fixed an intermittent CI failure (`tar: ./scripts/__pycache__: file changed
  as we read it`). The gate runs suites in parallel, and three tests, through
  `check_release_boundary.py` and `release_check.py` importing sibling
  scripts, wrote `__pycache__` into the source tree while other suites copied
  it. Those scripts and tests no longer write bytecode, `release_check.py`
  runs every suite with `PYTHONDONTWRITEBYTECODE=1`, and source copies in the
  tests exclude caches. A full gate run now leaves no `__pycache__` in the tree.

- Rewrote README.md, README.th.md, and the GitHub Pages landing page
  (`index.md`). Changes: a requirements section (Git and Python 3.9+
  everywhere), a what-it-does summary with example requests per task type, and
  a one-line start prompt that matches STARTUP.md. The old prompt asked agents
  to read the whole snapshot. New sections cover doctor and legacy-state
  migration, Windows update needs, and troubleshooting for Python/Git discovery
  and OneDrive online-only I/O errors. The stale `environments/` paragraph and
  the version-specific backup example are gone. Every documented command was
  run in a fresh project.

- The prose checker missed trailing contrast framing in real reader copy. It
  now treats "…ไม่ใช่แค่…", "ไม่ใช่เพียง…", and "not just/merely/simply" as
  zero-tolerance. "is not X; it is Y" with `;`, `:`, or an em dash is a review
  signal, because factual sentences share that shape. Tests cover both the
  framing that must fail and plain negation that must pass; the kit's own
  reports still pass `--strict`. `prompts/24_PROSE_STYLE.md` lists the new
  patterns.

## 8.0.1-python-core-canary — 2026-09-26

Fixes found by the first GitHub Actions run of 8.0.0:

- Python 3.9: `migrate_state.py`, `install-shared.py`, and
  `sync_workflow_registry.py` used `Path.write_text(newline=)`, which is
  Python 3.10+. They now write bytes.
- PowerShell on Linux/macOS (`pwsh`): when the Python finder found a single
  command such as `/usr/bin/python3`, PowerShell unrolled the one-element array
  and the wrappers tried to run `/`. The result is now always an array.
- Windows: `context.py` wrote through text-mode stdout, which turned every
  `\n` into `\r\n` and could exceed the byte budget it had just enforced. It
  now writes the measured UTF-8 bytes. Tests and validators decode child
  output as UTF-8 instead of the Windows code page.
- The context test resolves its temporary project path, so Windows 8.3 short
  names (as on GitHub's runners) do not break the source-path comparison.

## 8.0.0-python-core-canary — 2026-09-26

Breaking: installing requires Python 3.9 or newer on every platform.

- Added GitHub Actions CI (`.github/workflows/ci.yml`). Linux runs the full
  release gate on Python 3.9 and 3.13. Windows runs the platform-neutral
  suites plus the native Windows PowerShell 5.1 install, shared-runtime, and
  rollback test. CI never tags, releases, or deploys. `release_check.py
  --allow-unreleased` lets development commits pass without an empty
  Unreleased section; that result is never release-ready.
- `test-shared-runtime-v2.sh` uses `grep` instead of ripgrep, so a stock
  runner can run it.
- The wrappers report the version they found when Python is too old.

- One updater core: `scripts/apk_update.py` (`from-git`, `from-pages`).
  `install-from-git` and `update-from-pages` in Bash and PowerShell are now thin
  wrappers, sharing `scripts/apk-python.{sh,ps1}` to find Python. A parity
  harness against the previous Bash updater matched output, exit codes, and
  project files across 9 scenarios: dry run, apply, no newer, downgrade,
  git_ref/version mismatch, non-git clone path, branch ref, and missing repo URL.
  The one change is that an unreadable manifest now reports the kit's message
  first instead of curl's. The checked-out release still installs with its own
  installer, and manifests are read with urllib (https and file URLs).

- One installer core: `scripts/apk_install.py`. `install-to-project.sh` and
  `install-to-project.ps1` are now thin wrappers (12 and about 30 lines,
  replacing about 1,160 duplicated lines). A parity harness against the
  previous Bash installer matched byte-for-byte, including file modes, output,
  and exit codes, across 16 scenarios (fresh, user files, CRLF, managed block
  in the middle, malformed block, foreign snapshot/metadata/previous, migrated
  state, self-host, reinstall rotation, symlinked source, missing item). The
  only differences were test-folder paths in the error messages. Windows now
  gets the Bash behavior; the old PowerShell installer had drifted in five
  places.
- Python 3.9+ is now required to install on every platform, Windows included (owner decision; 3.8 is end-of-life and the scripts already used 3.9 APIs). The
  wrapper uses `py -3`, then `python3`, then `python`, and skips the Microsoft
  Store stub.
- Found on native Windows and fixed: renaming a just-renamed snapshot folder
  back during rollback could fail with `Access is denied`, leaving no active
  snapshot. Renames now retry sharing violations. Rollback continues past a
  failed step, never deletes `.previous` while it holds the only good copy,
  and prints manual recovery steps. The PowerShell wrapper no longer turns
  Python's stderr into a terminating error.

- `apk_doctor.py` no longer reads the next line as a field value when a field is
  empty. On an unfilled `PROJECT_STATE.md` template, it had reported the
  `Updated by` line as an invalid `Last updated` date. This affected 20 of 65
  local projects.

## 7.9.0-state-migration-canary — 2026-09-25

- Fixes from a read-only trial on real downstream projects (book, research
  data, policy). An initialized `PROJECT_STATE.md` now counts as onboarded
  even when `project.json` is still the placeholder template. Before, 38 of 40
  local projects were told to onboard again on every routed request. Survey
  analysis ("survey", "ผลสำรวจ", "แบบสอบถาม") now attaches the data-analytics
  method, matching the STARTUP example.

- `release_check.py` now runs the native-Windows shared-runtime test itself on
  a WSL host with the Windows `py` launcher. Without that host, or with
  `--skip-windows`, the result is never release-ready. Owner policy: every
  release runs it.
- The registry is now the only source of always-on policy text. New
  `policy_sources` point each policy to the heading that holds its full rule.
  `sync_workflow_registry.py` generates the "Always-On Policies" block in
  `STARTUP.md` and fails when that block is stale or a heading is missing.
- Added the legacy state migration contract (`config/STATE_MIGRATION.md`) and
  `scripts/migrate_state.py`. It runs as a dry run by default. `--write`
  appends a marked section to `PROJECT_STATE.md` and renames `state.json` to a
  dated backup, and a second run is a no-op. Installers no longer recreate
  `state.json` after migration. `apk_doctor.py` warns when a configured
  `state.json` is hidden by `PROJECT_STATE.md`. Added a legacy-state schema.

## 7.8.0-routing-schemas-canary — 2026-09-25

- Added JSON Schemas (draft 2020-12) in `config/schemas/` for the workflow
  registry, routing rules, the `.ai/apk.json` binding, and `.ai/project.json`.
  Kit-owned files reject unknown keys; `project.json` allows project keys.
  `scripts/validate_schemas.py` validates with the stdlib only, so native
  Windows needs no extra package, and it fails closed on unsupported keywords.
  It runs from `validate_prompt_catalog.py`. `apk_doctor.py` now reports schema
  errors in a project's binding and metadata. `tests/test-schemas.py` checks
  that 1,098 random mutations get the same verdict as the `jsonschema` library
  when it is installed.

- `route_task.py` and `context.py` write stdout as UTF-8. On native Windows,
  piping Thai routing output failed with a cp1252 `UnicodeEncodeError`. The
  Windows shared-runtime test now checks a Thai route through a pipe.

- Moved the router's bilingual vocabulary out of `scripts/route_task.py` into
  `config/routing-rules.json`. Priority, word boundaries, and combination logic
  stay in Python. Routing is unchanged: 4,998 requests in 3 project contexts
  gave output identical to before. `route_task.py --validate` (also run by
  `validate_prompt_catalog.py`) rejects malformed, duplicate, colliding,
  unregistered, or unused vocabulary. New `tests/test-routing-rules.py`.

- Installing the kit into its own source tree no longer appends the managed
  block to the canonical `AGENTS.md` or touches `CLAUDE.md`/`ANTIGRAVITY.md`.
  The check compares physical paths, so a symlinked path is also recognized.
  Bash and PowerShell behave the same, and normal project installs are
  unchanged.

## 7.7.1-windows-runtime-canary — 2026-09-25

- Fixed a shared-runtime defect found by the first native-Windows run. Without
  `PYTHONDONTWRITEBYTECODE`, `apk context` wrote `__pycache__` into the
  checksum-verified runtime, so every later `apk resolve` failed.
  `context.py` and the launcher now keep bytecode out of the runtime.
  Verification still rejects cache files, since a planted `.pyc` could
  bypass it, and the error now names the cache files and the fix.
- Native Windows shared-runtime v2 test passes with the Python install manager
  (`py`, Python 3.14).

- Routing fixes from a self-hosted v2 trial on this kit's own roadmap. File
  names such as `project.json` no longer match phrases like "new project".
  CI, GitHub Actions, JSON Schema, installer, PowerShell, wrapper, and source
  file names now signal software work. Software requests without a named
  output default to code. Bare "data" no longer selects data analytics in
  software work. Package releases count as software. Secret and credential
  checks attach the release-boundary gate.

- Corrected the benchmark fixture for official letters: drafting one must not
  select publication production, matching the routing contract test.
- Added `scripts/release_check.py`, one read-only release gate that checks
  version consistency across manifest/README/index/template/changelog, registry
  projections, the prompt catalog, the clean-tree and Git-history boundary, the
  full acceptance suite in parallel, and prints the shared-runtime content
  digest. `--tagged` also requires an annotated tag on HEAD.

## 7.7.0-workflow-architecture-canary — 2026-09-25

- Replaced the flat primary/secondary model with Workflow Architecture v2:
  one outcome owner plus bounded methods, lifecycle stages, quality gates, and
  state actions. The canonical registry now generates compatibility views.
- Corrected adversarial English/Thai routing, stage priority, ambiguity,
  project-state actions, Markdown state authority, and exact UTF-8 byte caps.
- Hardened shared runtime identity, binding path confinement, source-content
  drift detection, downgrade prevention, and transactional snapshot rollback.
- Made Bash installer updates same-filesystem atomic and permission-preserving;
  malformed markers, source symlinks, and transient caches now fail or stay out.
  Added equivalent PowerShell guards and the missing document-state templates.
- Added a public/private release boundary with dirty/untracked release gates,
  personal-path checks, forced `.env` blocking, broader token signatures, and
  fail-closed handling for large or non-UTF-8 release candidates.
- Reconciled dependency remediation: use the narrowest compatible shared or
  project-declared environment, respect explicit isolation/pinning contracts,
  inspect risky transactions, and require approval above 250 MB or for
  metered, GPU/CUDA, privileged, destructive, or uncertain changes.
- Corrected environment manifests: removed the non-standard `microconda` command,
  separated `ml-cuda118`, declared its PyTorch wheel index, and added PyMuPDF to
  the text baseline used by the book workflow.
- Made Git dry-runs use disposable clones, rejected failed fast-forward pulls,
  and replaced line-oriented JSON parsing with a real JSON parser.
- Reworked Markdown separator detection in the prose checker to avoid
  catastrophic backtracking and cover `***`, `___`, and spaced rules.
- Removed self-recursion from canonical `AGENTS.md`; APK doctor now treats the
  source root as authoritative over its downstream-package test snapshot.

## 7.6.0-prose-style-canary — 2026-09-25

- Added the Prose Style secondary workflow (`prompts/24_PROSE_STYLE.md`): write
  direct, evidence-backed prose and avoid formulaic AI-style patterns such as
  "not X, but Y", question-and-answer framing, slogan endings, signposting
  topic sentences, rhetorical bold, and dense semicolons, colons and dashes.
- Added `scripts/check_prose_style.py`, which counts those patterns in LaTeX,
  Markdown or text files, lists zero-tolerance hits by line, and flags rates
  above review thresholds.
- The router adds `prose-style` when a paper, book, document, course-material
  or policy request asks for writing, drafting, revising or polishing prose.

## 7.5.1-project-radar-canary — 2026-08-16

- Added an optional minimal Project Radar for cross-project status: one short
  row per active, waiting, blocked, or parked project, with a review date, one
  open loop, and one next action.
- Weekly review flags rows not reviewed for 14+ days so intentionally parked,
  blocked, and forgotten work are distinguished without duplicating project
  task lists, journals, calendars, time logs, or AI-use records.

## 7.5.0-book-writing-framework-canary — 2026-08-14

- Added reusable Book Writing profile contracts for book architecture, research
  integration, reference corpus, figure extraction, book graphics, and
  publication packaging.
- Added a user-visible profile/meta resolution report requirement with explicit
  `confirmed`, `inferred`, `N/A`, and `needs-user` states.
- Added reusable PDF reference extraction tools for bounded text/cache output,
  embedded raster images, and vector/full-page figure rendering.
- Added transactional updater infrastructure and clean benchmark evidence for
  selective context, cadence avoidance, and covered state-preservation safety.

## 7.4.0-transactional-update-canary — 2026-08-13

- Build and validate updates in a same-filesystem staging directory before
  switching the installed snapshot into place.
- Compare SHA-256 for every copied package file before allowing the snapshot
  switch.
- Retain the prior snapshot at `.ai/agent-project-kit.previous`; automatically
  restore it and installer-managed control files if a post-switch step fails.
- Treat missing package items as preflight failures instead of leaving a mixed
  or partial snapshot.
- Pin Pages-driven updates to the manifest `git_ref` and reject a checked-out
  ref whose package version differs from the advertised manifest version.
- Add Bash and PowerShell regression coverage for incomplete sources,
  successful swaps, post-switch failures, rollback cleanup, state preservation,
  exact-ref selection, and version-mismatch rejection.

## 7.3.0-book-writing-canary — 2026-08-13

- Added Book Writing as a full evidence-first primary route with a reusable,
  project-resolved profile and split validator; retained the complete sharp
  method rather than replacing it with an abbreviated generic prompt.
- Recast Document Production as the secondary Publication Production workflow
  for written/reflowable build, conversion, export, and final QA without
  imposing its fallback frame on book projects.
- Added Presentation Production as a secondary workflow with project-contract,
  master/layout, accessibility, media/motion, render/export, target-viewer, and
  final-artifact gates plus pipeline/style/QA templates.
- Production routing is lifecycle-sensitive: prose/story planning does not load
  production; real publication/deck creation, rendering, export, and final QA do.
- Fixed structured context so a presentation deliverable loads the Presentation
  primary even when its surrounding subject domain is education or governance.

## 7.2.3-shared-runtime-v2-canary — 2026-08-06

- Prepared shared-runtime binding schema v2 with separate synced package and
  machine-local homes through `APK_SHARED_ROOT` and `APK_MACHINE_HOME`.
- Kept `APK_HOME`/`--home` compatibility, added guarded project-binding
  rollback, and retained schema-v1 resolution during migration.
- Added temporary multi-machine, project-content leakage, read-only runtime,
  self-host source-preservation, and rollback acceptance coverage.
- Canonicalized aggregate checksum ordering by relative path so one shared
  artifact verifies consistently from WSL/Linux and native Windows.
- Documented Windows PowerShell recovery for WSL2/OneDrive long-path I/O errors.
- Added opt-in, idempotent POSIX shell configuration for shared/machine roots
  and launcher `PATH`, with existing rc content preserved.
- Made normal upgrades discover shared/machine paths from environment variables
  or the existing machine-local config instead of requiring repeated CLI paths.

- Added `scripts/repair_thai_wordbreak_docx.py` as the standard post-build
  finalizer for AI-generated Thai DOCX files.
- Documented explicit Thai complex-script and English proofing-language markup,
  mixed-run splitting, text-preservation checks, and Word visual QA.
- Applied repair across the document body, headers, footers, footnotes,
  endnotes, and comments rather than only the main document story.
- Corrected Thai runs to use `w:lang/@w:val="th-TH"` as well as Thai
  East-Asian/bidirectional metadata; Latin segments use `en-US`. This fixes the
  prior behavior where Word could still apply English space-only wrapping and
  proofing rules to Thai text.
- Added a mixed Thai/English regression test using a real clause-style sentence.
- Made Thai DOCX repair an explicit Agent Project Kit instruction in `AGENTS.md`,
  `START_HERE.md`, and the routed document-production prompt, including required
  invariant checks and pipeline/QA recording.
- Added downstream-install coverage so project snapshots receive the repair tool.

## 7.1-shared-runtime-canary — 2026-08-03

- Added a persisted 14-day update notice that checks only the published
  manifest, reports a newer version, and never installs automatically.
- Added an opt-in shared-runtime prototype with immutable side-by-side versions.
- Added exact project binding through `.ai/apk.json` and explicit resolver errors
  for missing or mismatched versions.
- Added a package file manifest and aggregate SHA-256 pinned in the project
  binding; the resolver now rejects missing, added, or modified runtime files.
- Kept the existing per-project snapshot installer as the unchanged default.
- Added isolated tests for install, resolve, context execution, missing-version
  failure, content tampering, snapshot rollback, and root non-recursion.
- Defined promotion gates and rollback as removing the binding while retaining
  the existing project snapshot.

## 7.0.2-onedrive-route-audit — 2026-08-03

- Audited all 47 discovered OneDrive `PROJECT_STATE.md` markers: 27 configured
  projects and 20 placeholder states.
- Reviewed configured routes across education, research, governance, software,
  administration, advising, presentations, and technical fallback work.
- Added regression coverage for seminars, course decks, IOI/POSN governance,
  research supervision, correspondence, nominations, and academic-rank files.
- Removed broad code signals such as generic `test`, `build`, and `package`
  mentions when they do not express a software deliverable.
- Kept clarification intentionally for a context-only parent workspace and a
  technical DIY project outside the core routes.

## 7.0.1-route-hardening — 2026-08-03

- Trialed structured routing read-only against six real downstream projects:
  educational policy, course development, research paper, software, compliance
  operations, and council presentation.
- Fixed `manuscript` being misclassified as software because it contains the
  substring `script`.
- Made explicit output forms such as presentation outrank subject terms such as
  policy when selecting the deliverable axis.
- Added real failure cases to bilingual routing fixtures.

## 7.0-structured-context — 2026-08-03

- Added structured four-axis routing: domain, deliverable, methods, and lifecycle.
- Added declarative route, workflow, and policy configuration under `config/`.
- Added `scripts/context.py` to compile a minimal auditable context bundle with
  source, byte, and estimated-token metrics.
- Added non-destructive `project.json`, `state.json`, and `local-resources.json`
  alongside Markdown compatibility state.
- Added bilingual routing fixtures and structured-context acceptance tests.
- Kept existing Markdown state and prompts as compatibility/human-readable
  interfaces during incremental downstream migration.

## 6.39-composable-prompt-catalog — 2026-08-03

- Added `prompts/catalog.json` as the machine-readable source of truth for
  prompt role, trigger, cadence, and composition.
- Enforced one primary route and at most two secondary workflows per request.
- Classified all 22 prompts as primary, secondary, one-time, or reference.
- Split Presentation from Course Material Development, converted the legacy
  policy prompt into a redirect, and reduced machine discovery to a conditional
  one-time workflow.
- Added prompt-catalog validation to the acceptance suite.

## 6.38-practical-route-coverage — 2026-08-03

- Added Software Development & Automation as a primary route; web development
  is now a focused subtype rather than a competing top-level category.
- Added Administrative & Professional Operations for compliance, deadlines,
  correspondence, dossiers, and professional case management.
- Added Strategy & Advisory as a secondary workflow for mixed deliverables.
- Added a Technical / Other fallback while keeping personal finance under its
  project-specific workflow.
- Extended doctor checks to flag placeholder and stale `PROJECT_STATE.md` files.

## 6.37-education-policy-route — 2026-08-03

- Added Educational Policy Development as a seventh primary work route for
  university governance, education agencies, curriculum policy, standards, and
  academic-competition governance.
- Clarified routing by deliverable: policy/decision work uses the policy route;
  studies and evidence synthesis use Research Activities.
- Defined Research Activities as a secondary evidence workflow when supporting
  an educational policy deliverable.

## 6.36-work-type-router — 2026-08-03

- Changed startup routing to six primary work types: Web Development, Research
  Activities, Content Analysis, Data Analytics, Presentation, and Course
  Material Development.
- Added focused route prompts for web development, content analysis, data
  analytics, and course material development.
- Reclassified resume, onboarding, reviewer response, document production, and
  package maintenance as secondary workflows rather than competing task types.

## 6.35-fast-start-router — 2026-08-03

- Added `STARTUP.md` as a three-file startup contract with task routing and
  conditional context loading.
- Added `scripts/run-once.py` to record successful project- or machine-scoped
  checks with optional expiry; failed commands are not recorded.
- Added read-only `scripts/apk_doctor.py` consistency checks.
- Made installer-managed `AGENTS.md` blocks upgradeable and concise while
  preserving user-authored content.
- Stopped repeated installs from appending duplicate installation log entries.
- Added repeatable fast-start acceptance tests.

## 6.34-readme-refresh — 2026-07-28

- Refreshed `README.md` and `README.th.md` so the repository README content
  matches the newer GitHub Pages positioning.
- Added clear current-path guidance for `.ai/agent-project-kit/` and
  `.ai/agent-project-kit-source/`.
- Documented where project-specific prompt packs should live so they are not
  placed inside the managed kit snapshot.

## 6.33-gh-pages-content — 2026-07-28

- Added `index.md` as the GitHub Pages landing page instead of relying on the
  repository README rendering alone.
- Summarized current install paths, update checks, first-install conflict
  behavior, and project prompt-pack placement for readers arriving from Pages.
- Included `index.md` in package contents and installer snapshots.

## 6.32-agent-project-kit-path — 2026-07-28

- Changed the canonical installed snapshot path to `.ai/agent-project-kit/`.
- Kept `.ai/computing-environment/` as a legacy migration path only.
- Changed local git clone/source examples to `.ai/agent-project-kit-source/` so
  the source clone does not collide with the installed snapshot.

## 6.31-first-install-conflict-guard — 2026-07-28

- Added first-install conflict guards for `.ai/agent-project-kit/`,
  `.ai/COMPUTING_ENVIRONMENT_VERSION.md`, and
  `.ai/INSTALLATION_INFO.md`.
- Installers now stop on same-name non-kit files or directories instead of
  overwriting or moving existing user content.
- Root client files such as `AGENTS.md`, `CLAUDE.md`, and `ANTIGRAVITY.md` keep
  the existing append-managed-block behavior.

## 6.30-gh-pages-update-check — 2026-07-28

- Added `scripts/update-from-pages.sh` and `scripts/update-from-pages.ps1`.
- The new update path checks the GitHub Pages `manifest.json` first, reports
  package/schema differences, and only calls the existing git updater when a
  newer or different package version is found.
- Existing project-local `.ai/` state is still preserved; updated package
  concepts are refreshed under `.ai/agent-project-kit/`.

## 6.29-research-project-prompts — 2026-07-12

- Added `prompts/13_RESEARCH_PROJECT_PROMPTS.md` for research-oriented projects.
- The prompt pack covers deep dives, recent literature reviews,
  counter-argument checks, source credibility verification, competitive or
  alternative analysis, trend scans, data interpretation, expert breakdowns,
  and concise research briefs.
- Added a research-project startup prompt that routes agents to the right
  research mode before scanning or browsing broadly.

## 6.28-existing-project-update — 2026-07-12

- Added `UPDATE_EXISTING_PROJECT.md` with a preflight, dry-run, apply, verify,
  schema-decision, and rollback loop for projects that already have the kit.
- Added `--dry-run` support to `scripts/install-from-git.sh` and `-DryRun` to
  `scripts/install-from-git.ps1`.
- Updated README and install docs so existing-project updates use
  `install-from-git` and preserve project-local `.ai/` state.

## 6.27-readme-changelog — 2026-07-11

- Added this changelog and included it in the installed package snapshot.
- Updated the English and Thai README files with a concise benefit statement.
- Kept public README wording lightweight while pointing agents to project-local
  state, machine/version metadata, hierarchy context, and deadline-aware resume.

## 6.26-version-update-check — 2026-07-11

- Added startup reporting of the installed Agent Project Kit package name and
  version from `.ai/COMPUTING_ENVIRONMENT_VERSION.md`.
- Added periodic update-check guidance: check upstream when no prior check
  exists, after 14 days, before package-level/release work, or when requested.
- Updated installers and metadata templates to record update-check cadence.

## 6.25-status-deadline-dashboard — 2026-07-11

- Added status/deadline dashboard fields to project state and review templates.
- Updated resume prompts so projects with deadlines start from last-session
  status and next actions ordered by priority and due date.

## 6.24-project-local-loops — 2026-07-11

- Clarified that L1/L2/L3 loop diagnosis is local to the current project or
  hierarchy level before using parent context.

## 6.23-hierarchy-resume — 2026-07-11

- Clarified hierarchical resume behavior: reuse known parent summaries and
  compatible machine profiles, but keep child/subproject state sharper and local.

## 6.22-public-readme-trim — 2026-07-08

- Simplified public README pages into a lighter install-and-test introduction.
- Kept deeper workflow and storage policy in internal package files instead of
  the public landing pages.
