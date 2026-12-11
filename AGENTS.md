# Agent Instructions

Shared instructions for every AI agent tool working in this repository. This
file is the single source of instructions; edit it, never an adapter file.

## Project

Groundcast: a local web app (browser UI plus a local Python service) that
turns the owner's own study materials into podcast-style audio sessions, in
which every statement is grounded in those materials.

## Commands

- Install for a user in one step: `install.cmd` (Windows) or `./install.sh`
  (creates or updates the environment, then runs `groundcast setup` in it).
- Choose the optional parts (PyTorch build from `nvidia-smi`, speech
  recognition, Piper, API backend; the choices live in
  `src/groundcast/install.toml`): `groundcast setup` (`--yes`, `--dry-run`,
  `--torch <build>|keep`, `--[no-]asr`, `--[no-]piper`, `--[no-]api`).
  Check the installation: `groundcast doctor` (also `GET /api/doctor`).
- Start without a terminal: `groundcast launch` (what the desktop and menu
  shortcuts run, through pythonw on Windows; starts the service if needed,
  opens an app window, and stops the service once no page is open and no
  work runs; settings in `[launcher]`). Make the shortcuts:
  `groundcast shortcut` (`--remove`, `--no-desktop`); setup offers them.
- Create the environment: `conda env create -f environment.yml`
- Activate it: `conda activate groundcast_env_py312`
- Apply edits to `environment.yml`: `conda env update -f environment.yml`
  (it installs this package in editable mode with the `dev` extra).
- Add speech synthesis: `pip install -e ".[tts]"`; speech recognition for
  video and audio: `pip install -e ".[asr]"` (for its GPU use, also
  `pip install nvidia-cublas-cu12 "nvidia-cudnn-cu12>=9,<10"`); the Piper
  fallback voices: `pip install piper-tts` (GPL; groundcast only runs the
  program); the API backend: `pip install -e ".[api]"`.
- GPU speech synthesis (the owner's machine: RTX 3070 Laptop, sm_86, driver
  595.97): `pip install "torch==2.14.1+cu130" --index-url
  https://download.pytorch.org/whl/cu130`. Re-run it after anything that
  reinstalls torch from PyPI, which brings back the CPU build.
- Test: `python -m pytest` (fake LLM backend, silent TTS; no network).
- Rebuild the brand kit from its tokens and config: `python -m
  groundcast.icon` (checks the kit, then rewrites `assets/brand/` and its
  copies; see `assets/brand/README.md`).
- Run the app: `groundcast serve` (http://127.0.0.1:8765/); other commands:
  `groundcast --help`.
- Verifier baseline: `groundcast eval --runs 3` (calls the configured LLM
  backend; reports detection and false-flag rates and balanced accuracy on
  `evals/seeded/`, overall and per item tag, such as `hard` or one error
  type, with a table of the labels given; exits non-zero when they miss the
  pass thresholds in the `[evaluation]` settings).
- Script quality: `groundcast eval-quality` (writes scripts for the briefs in
  `evals/quality/` and scores them with the LLM judge against the fixed
  criteria in `prompts/judge.md`; run it before and after a prompt change,
  with `--generations 2` or more since scripts vary, and keep the change
  only if the scores improve).

## Code layout

- `src/groundcast/`: `ingest/` (PDF, Office, web pages; speech
  recognition for video and audio and OCR for scans and images, whose text
  waits for the user's review), `material_view.py` (source labels, links,
  and the per-material text view), `pipeline/` (writer, verifier,
  editor, run), `llm/` (the `LLMBackend` interface and its Claude Code
  CLI, Codex CLI, and API backends), `elicit.py` (brief by dialogue), `voice_direction.py` (pace
  per segment), `tts/`, `sessions.py` (export), `qa.py` and `quiz.py`
  (text Q&A and quizzes), `trash.py` (deleted materials, sessions,
  questions, quizzes, and concepts, with their profile rows, until
  restored or purged), `profile/` (the SQLite profile:
  preferences, inferred preferences and ranked suggestions, session
  feedback, concept table, quiz results, event log), `web/` (FastAPI app and
  static UI), `evaluation/`, `install.py` and `install.toml` (`groundcast
  setup`), `doctor.py` (`groundcast doctor`), `launcher.py` (`groundcast
  launch`), `shortcuts.py` and `icon.py` (`groundcast shortcut`). `icon.py`
  holds the one drawing of the brand (a flat G of sound waves whose crossbar
  is the ground line, with a simpler drawing at 24 px and below), and
  `wordmark.py` the product name and tagline as Fraunces outlines, written
  by `scripts/outline_wordmark.py`. The brand kit in `assets/brand/` (see its
  README) follows the repo-brand System layout: `brand.tokens.json` holds
  the colours and `brand.config.json` the elements, exports, copies, and
  contrast pairs, and its `svg/`, `png/`, and `palette/` files are the
  drawing's output (`BRAND_FILES` and the palette), copied as the config
  says to `web/static/favicon.svg`, `logo.svg`, and `wordmark.svg`, the
  README banners in `.github/assets/`, and `brand_palette.json`, the only
  brand file read at run time. The shortcut icons are rendered from the
  drawing at install time. The tracked binary images are
  `assets/brand/png/social/social-preview-dark.png` (listed in
  `RASTER_FILES`), rendered with resvg-py from its SVG and carrying that
  SVG's SHA-256, and the README demo recordings in `assets/demo/` (see its
  README), which `scripts/record_demo.py` records from the live app as
  `olm-session.toml` there describes, with a real LLM run. After changing
  the drawing, the tokens, or the config, run `python -m groundcast.icon`
  to rewrite the drawn files (tests compare them). The page links the
  favicon and logo with the drawing's digest, and on Windows the launcher
  sets the .ico on the app windows, since the browser would show its
  cached, stretched favicon there.
- Prompts live in `src/groundcast/prompts/*.md`; `rubric.md` is shared by
  the Writer, reviser, and Editor prompts; `dialogue.md` and `recall.md` are
  added to the Writer prompt for two-host sessions and recall prompts.
- Tests mirror the modules (`tests/test_<module>.py`); the fake LLM backend,
  the scripted pipeline run, and shared fixtures live in `tests/conftest.py`.
- Every setting is a field in `src/groundcast/config.py`; add new ones there
  and to `config/groundcast.example.toml` (a test keeps the two in step).
- Tests and eval materials must be self-written or openly licensed.
- `references/` holds the distillation sources (books, papers, transcripts)
  on the local machine only; git tracks just its README register. Rules
  distilled from them, in our own words with source IDs, go in
  `docs/distillation/`; never copy source text into prompts or docs.

## Conventions

- The product name is Groundcast (capital G) in prose, the UI, window
  titles, and shortcuts; `groundcast` stays for the command, the Python
  package, file and folder names, and identifiers such as the data directory.
- Commits and branching follow `.gitmessage` (see its `Workflow:` and
  `Adopted:` lines); the `git-*` skills, installed per user, apply it.
  `.gitmessage` is normative for the repository's commit and merge
  messages and wins over any skill's reading of it.
- `README.md` and `CONTRIBUTING.md` are canonical English; each
  translation (`docs/i18n/<NAME>.<locale>.md`) changes in the same change
  set. The `repo-docs` skill owns the front-page documents (README,
  CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, LICENSE, and when needed TERMS,
  NOTICE, and COPYING), their translations, the header images in
  `.github/assets/`, and the settings record `.github/settings.yml`.
  README files may use emoji; README and CONTRIBUTING files and their
  translations may use non-English text.
- `.github/settings.yml` records the GitHub "About" panel (description,
  website, topics) and the template flag. GitHub does not read it: change
  the file first, then apply it on GitHub by hand; a change made on GitHub
  is copied back into the file.
- `.github/rulesets/protect-main.json` records the GitHub ruleset that
  blocks deleting and force-pushing `main`. GitHub does not read it
  either: it is imported on GitHub by hand, and only when the user asks
  for it. A change made on GitHub is copied back into the file.

## Layout

- `AGENTS.md` (this file): instructions. Tools that do not read it get a
  thin adapter that imports it, never a copy; `CLAUDE.md` holds only the
  `@AGENTS.md` import.
- `.agents/skills/<name>/SKILL.md`: project-specific skills, when the
  project has any (it has none now). General skills, such as the `git-*`
  and `repo-*` skills, are installed per user, not here. A tool that reads
  skills only from its own directory gets a relative link,
  `.<tool>/skills -> ../.agents/skills`.
