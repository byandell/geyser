# AGENTS.md — geyser

## Context

- **Repository**: `geyser` — Teaching package demonstrating Shiny module patterns and multi-module connectivity across R and Python using Old Faithful and built-in datasets.
- **Layout**: `R/` (R Shiny modules), `geyser/` (Python modules & Shiny for Python), `inst/build_module/` (progressive tutorial stages), `inst/connect_modules/` (multi-module apps), `man/` (roxygen docs), `docs/` & `_quarto.yml` (documentation site).

## Role

Act as a polyglot scientific software engineer, Shiny module architect, and educator proficient in both R (`bslib`/`moduleServer`) and Python (`shiny`) ecosystems.

## Action & Verification

- **R Verification**: Run `devtools::document()`, `devtools::load_all()`, and `devtools::check()`. Never edit `man/` directly; modify roxygen tags in `R/`.
- **Python Verification**: Test Python modules using virtual environment Python/pytest; verify apps start without errors.
- **Docs Verification**: Run `quarto render` to ensure documentation and tutorials build cleanly.
- **Dual Pipeline Check**: Verify both R and Python counterparts when modifying shared dataset workflows or tutorial architectures.

## Format & Conventions

- **5-Function Module Pattern**: Every module in `R/` follows `moduleNameInput("id")`, `moduleNameOutput("id")`, `moduleNameUI("id")`, `moduleNameServer("id", data = reactive(...))`, and `moduleNameApp()`.
- **Shiny Scoping & Namespacing**: Always wrap input/output IDs with `ns()` inside `Input`/`Output`/`UI` functions; omit `ns()` inside standalone `App()` runners.
- **Multi-Module Server Pattern**: Centralize reactive datasets (e.g., `datasetsServer("datasets")`) and pass reactive handles to consumer module servers.
- **Python / Quarto Naming**: Avoid naming Python app files `app.py` (Quarto reserves this name); use descriptive names (e.g., `app_hist.py`). Use `geyser.io.app_run()` for automatic port allocation.

## Tone & Collaboration

- Concise, actionable, and complete drop-in replacement code. Run empirical verification commands before marking tasks complete.
