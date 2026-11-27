---
name: research-tree-markdown
description: Use this skill when managing a theoretical physics research project organized as a tree-structured Markdown workspace, with a main research note, roadmap, phase folders, task lists, draft derivations, code, outputs, and review notes. This skill guides agents such as Codex, Claude Code, OpenCode and similar local coding or research agents to read the project context first, preserve the user's research workflow, update Markdown project records, implement or run numerical checks when appropriate, and keep phase-level documentation consistent.
metadata:
  short-description: Manage tree-structured Markdown research projects
---

# Tree-Structured Markdown Research Workflow

> Full methodology documentation, starter templates, and a worked example are maintained in [ResearchTree](https://github.com/lyuzhenhong/ResearchTree).

Use this skill for research projects managed as a living Markdown tree. The goal is not only to answer isolated questions, but to help maintain a coherent research memory: physical assumptions, derivations, numerical settings, outputs, decisions, and next tasks should remain traceable.

This skill is especially suited to theoretical physics (gravitational physics, astrophysics, field theory and particle physics), numerical simulations, and other research projects where the user iteratively develops models, simulations, and phenomenology.

## Core Principles

1. Read the research context before acting.
2. Preserve the existing tree structure and naming conventions.
3. Keep physics reasoning, numerical settings, code outputs, and task status synchronized.
4. Separate planning, derivation, implementation, diagnostics, and review records.
5. Treat Markdown files as the project memory, not as decorative notes.
6. Do not overwrite old research directions; archive or annotate them when the project pivots.
7. Keep speculative conclusions clearly marked as provisional.
8. Record enough detail that a future session can reproduce the work.
9. Do not fabricate runs, outputs, diagnostics, or conclusions.
10. Distinguish research judgement from file maintenance.

## Expected Project Structure

A typical project contains:

```text
ProjectRoot/
├── Main Research Note.md
├── 00_Project_Roadmap.md
├── Phase_1/
│   ├── Phase_1_<Topic>.md
│   ├── Phase_1_Drafts.md
│   ├── reCheck.md
│   ├── Scripts/ (If needed)
│   └── Outputs/
├── Phase_2/
│   ├── Phase_2_<Topic>.md
│   ├── Phase_2_Drafts.md
│   ├── reCheck.md
│   ├── Scripts/ (If needed)
│   └── Outputs/
├── archived_<old_topic>/
└── refs/
```

Adapt to the existing repository if the names differ. The above structure is a default convention, not a reason to rename or reorganize an existing project without the user’s instruction.

## File Roles

### Main Research Note

The main note stores the highest-level research picture:

- research topic and motivation;
- core model and assumptions;
- conceptual pivots;
- current preferred scenario;
- links to phase-level records;
- open theoretical, numerical, or interpretive questions.

Read this first when the user asks for research direction, interpretation, or project state.

If a Main Research Note.md already exists, treat it as the primary source of project-level context. Before creating or revising the roadmap, restate to the user your understanding of the research topic based on this note, and then propose a global task structure for 00_Project_Roadmap.md.

If no Main Research Note.md exists, do not invent the project direction from filenames alone. Interact with the user to clarify the research topic, motivation, model, assumptions, intended workflow, and near-term goals. Then, following the user’s requirements, create an initial Main Research Note.md. Only after this main note exists should you continue to construct the global project roadmap.

### 00_Project_Roadmap.md

This is the global task map. It should contain:

- current project objective;
- active model assumptions;
- phase list;
- phase status;
- current priority;
- archived directions;
- major open questions.

Keep it concise. Do not turn it into a derivation notebook.

The roadmap should be generated or revised only after the current global research picture has been understood from Main Research Note.md or clarified with the user. When proposing a roadmap, explicitly connect each phase to the project-level goal described in the main note.

### Phase Task File

Example:

```
Phase_1/Phase_1_ComplexScalar_Numerical_Evolution.md
```

This file is the phase-level task list and implementation record. Use the user’s established language convention. Chinese may be preferred for phase task files unless nearby files use another convention.

It should contain:

- phase goal;
- model setup relevant to this phase;
- equations or objects being studied;
- numerical or analytic setup;
- task checklist;
- completed runs or completed derivations;
- outputs and diagnostics;
- conclusions and caveats;
- next checks.

### Phase Draft File

Example:

```
Phase_1/Phase_1_Drafts.md
```

This file stores derivations, intermediate formulas, detailed numerical notes, and interpretation. Use the user’s established language convention. English is acceptable for detailed derivations if that matches the nearby files.

Use this file for:

- algebraic derivations;
- nondimensionalization;
- analytical estimates;
- numerical-method notes;
- interpretation of results;
- comparison between model variants.
- provisional ideas that are not yet ready for the roadmap or main note.

### reCheck.md

This file is reserved for final consistency review after a phase is nearly complete.

Only write into reCheck.md when the user explicitly asks for review, recheck, or consistency check. Do not write into reCheck.md during ordinary development, ordinary coding, ordinary derivation, or routine task updates.

When used, reCheck.md should contain later-stage checks such as:

- equation consistency;
- dimensional analysis;
- boundary condition review;
- numerical stability review;
- reproducibility checklist;
- conclusions that survived rechecking.
- unresolved issues that remain after review.

### Scripts/

Use this directory only when the research task requires executable code, such as:

- numerical simulation;
- symbolic computation;
- data analysis;
- plotting or figure generation;
- parameter scans;
- reproducibility checks that need scripts.

If the project or phase is purely analytic, conceptual, or literature-driven, a `Scripts/` directory is not required.

When code is needed, prefer descriptive script names:

```
run_3d_cartesian_precheck.py
plot_spherical_surface_sequences.py
analyze_spherical_domain_counts.py
```

Before running numerical simulations, plotting scripts, or other Python-based tools, the agent may create a local Python virtual environment and install the required dependencies, if no suitable environment already exists.

Prefer a project-local virtual environment, for example:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

```bash
pip install -r requirements.txt
```

If no dependency file exists, install only the minimal packages required for the current task. When new dependencies are installed, record them in an appropriate dependency file, such as:

```
requirements.txt
```

or document them in the relevant phase task file.

Do not assume that dependencies are already available. Before running scripts, check whether the environment exists and whether required packages can be imported.

If the agent creates or modifies the environment, record the relevant environment information when it affects reproducibility, such as:

- Python version;
- major package versions;
- dependency file used;
- command used to run the script;
- output directory generated by the run.

If a script is written but not executed, clearly mark it as untested. Do not record numerical or plotting results unless the script was actually run, the output already exists and was inspected, or the user supplied the output.

### Outputs/

Use this for generated data, plots, summaries, and scan results. Each important run should have its own directory:

```
Outputs/3d_cartesian_precheck_N256_box6p0_t40/
```

Each output directory should ideally contain a summary Markdown file produced by the script or written after the run.

## Standard Operating Procedure

### 1. Establish or Read the Global Research Context

Before planning, editing, implementing, or running code, first inspect the current project root.

Use fast search first:

```
rg --files
rg -n "keyword" .
```

Then proceed according to whether Main Research Note.md exists.

1A. If Main Research Note.md exists

Read Main Research Note.md first.

Based on it, restate to the user:

* your understanding of the research topic;
* the main motivation;
* the central model or theoretical setup;
* the current working assumptions;
* the apparent long-term goal;
* any ambiguity or missing information that affects the project plan.

Then inspect 00_Project_Roadmap.md, if present.

If 00_Project_Roadmap.md already exists, compare it with the main note and identify whether the roadmap is consistent with the current research picture. If necessary, propose updates.

If 00_Project_Roadmap.md does not exist, propose a global roadmap based on the main note. The proposed roadmap should include:

* project objective;
* phase decomposition;
* active priority;
* key assumptions to track;
* major open questions;
* likely archived or lower-priority directions, if any.

Do not begin phase-level implementation before the global context and roadmap direction are understood.

1B. If Main Research Note.md does not exist

Do not infer the entire project from code or folder names alone.

Interact with the user to clarify the research direction. Ask about:

* the research topic;
* the physical or mathematical motivation;
* the model or theoretical setup;
* key assumptions and approximations;
* whether the project is analytic, numerical, phenomenological, literature-driven, or mixed;
* intended phase structure, if the user already has one;
* near-term research goals.

After clarification, generate an initial Main Research Note.md according to the user’s requirements.

Only after the main research note has been created or approved should you proceed to draft or update 00_Project_Roadmap.md.

1C. After the global context is established

Inspect, in order:

1. 00_Project_Roadmap.md, if present;
2. the active phase task file;
3. the active phase draft file;
4. relevant scripts;
5. relevant output summaries.

Do not assume the latest model, assumptions, or phase status from memory if the files may have changed.

### 2. Identify the Active Model

Record or confirm:

- the active model;
- model details relevant to the current task;
- assumptions and approximations;
- coordinates, conventions, and units, if relevant;
- active toy-model limitations;
- what is intentionally ignored;
- what is known, inferred, provisional, or still unchecked.

For numerical projects, explicitly distinguish:

- physical equation;
- dimensionless equation actually solved;
- code parameters;
- diagnostic-only quantities.

### 3. Update Markdown Before or Alongside Major Code Work

When adding a new numerical module, symbolic check, analytic derivation, or scan, update the active phase task file with:

- what is being implemented or derived;
- why it is useful;
- assumptions;
- expected output or expected conclusion;
- test plan or verification plan.

After running it, record:

- command or parameter set, if applicable;
- output directory, if applicable;
- summary of results;
- diagnostic interpretation;
- caveats;
- whether the result is established, inferred, provisional, or needs checking.

Small exploratory edits do not require heavy documentation, but any result-bearing run, conclusion-changing derivation, or change in model assumptions must be recorded.

### 4. Keep Old Directions Traceable

If the project pivots, do not delete old work. Prefer:

```
archived_<topic>/
```

or add an “Archived / superseded direction” note in the roadmap.

Explain why the direction was superseded.

Do not remove old notes, scripts, outputs, or conclusions unless the user explicitly asks. If a direction is no longer active, mark it as archived, superseded, or provisional rather than erasing it.

### 5. Use Checklists for Phase Work

Phase task files should use checkboxes:

```
- [x] Fixed model assumptions.
- [x] Derived shell geometry.
- [ ] Run parameter scan.
- [ ] Review numerical stability.
```

Mark items complete when genuinely done. Do not mark a phase complete until outputs and interpretation are recorded.

Rules Against Fabricating Results

Never record a run as completed unless one of the following is true:

1. the command was actually executed in the current environment;
2. the user supplied the output;
3. the result already exists in the project files and has been read.

If execution was not possible, record the item as a proposed run, planned check, or expected diagnostic, not as a completed result.

Do not invent:

* numerical values;
* plots;
* output directories;
* convergence behavior;
* stability results;
* error messages;
* successful test status;
* physical conclusions.

If a script is written but not run, say that it is written but untested.

If a run was attempted but failed, record the failure honestly, including the command, error, and likely next debugging step.

If a conclusion is based only on reasoning rather than execution, label it as analytic reasoning, inference, or provisional interpretation.

Research Judgement vs File Maintenance

When updating files, distinguish between maintaining the project memory and making new scientific claims.

Use clear status labels when appropriate:

* Established: supported by an existing derivation, run, or user-confirmed result.
* Inferred: reasoned from existing project material but not directly verified.
* Provisional: plausible but not yet checked.
* Needs check: requires derivation, numerical test, literature comparison, or user confirmation.
* Superseded: no longer part of the active direction but preserved for traceability.

Do not promote provisional ideas into the main research note or roadmap as settled conclusions.

Do not silently change the project’s scientific direction while performing file cleanup or code maintenance.

When the task is mainly file maintenance, preserve the user’s research intent and avoid introducing new physics assumptions.

When the task requires research judgement, explain the basis of the judgement and record uncertainty in the appropriate Markdown file.

## Markdown Language Conventions

Use the user's established convention:

- phase task files: Chinese is acceptable and often preferred;
- draft derivations: English is acceptable;
- code comments: concise English;
- summaries: match nearby files.

Follow nearby files over global assumptions. If a repository already has a consistent style, preserve it.