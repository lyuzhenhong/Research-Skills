# Research-Skills

> [ResearchTree](https://github.com/lyuzhenhong/ResearchTree) · [Research-Trellis](https://github.com/lyuzhenhong/Research-Trellis) · **Research-Skills** · [BlackHole-Env-Agent](https://github.com/lyuzhenhong/BlackHole-Env-Agent)

**Portable, human-in-the-loop agent skills for theoretical-physics research: field surveys, idea feasibility checks, tree-structured research memory, and scientific writing.**

Designed for coding and research agents including Codex, Claude Code, OpenCode, Kiro, and Cursor.

## Research Skill Lifecycle

```mermaid
flowchart LR
    S[research-topic-survey<br/>Map unfamiliar field] --> I[research-idea-check<br/>Literature + minimal model + checks]
    I --> G{Researcher Decision Gate}
    G -->|Proceed| T[research-tree-markdown<br/>Tree-structured research workspace]
    G -->|Archive / Pivot| I
    T --> W[research-writing / prl-draft-writing<br/>+ markdown-math-writing]
```

## Included Skills

| Skill | Role | Human Checkpoints | Primary Artifacts |
| --- | --- | --- | --- |
| [`research-topic-survey`](research-topic-survey/SKILL.md) | Map an unfamiliar research field via anchor papers and citer neighborhoods | S1 Scope, S2 Anchors, S4 Field Map, S5 Report | `00_status.md`, `paper_map.md`, `survey_report.md` |
| [`research-idea-check`](research-idea-check/SKILL.md) | End-to-end novelty positioning + minimal physical model + numerical feasibility check | A1 Question, A3 Literature, B1 Test Plan, B2 Steps, B3 Judgment, C Report | `ref_list.md`, `idea_test.md`, `derivations.md`, `feasibility_report.md` |
| [`research-tree-markdown`](research-tree-markdown/SKILL.md) | Maintain long-horizon projects as a living Markdown tree ([full framework & templates](https://github.com/lyuzhenhong/ResearchTree)) | Roadmap approval, research pivots, phase sign-off | `Main Research Note.md`, `00_Project_Roadmap.md`, `Phase_*/`, `reCheck.md` |
| [`research-writing`](research-writing/SKILL.md) | Write self-contained, question-driven scientific notes and reports | Scope & claims verification | Notes, literature syntheses, reports |
| [`prl-draft-writing`](prl-draft-writing/SKILL.md) | Draft and polish concise *Physical Review Letters* manuscripts | Core PRL message & claim audit | LaTeX / manuscript sections |
| [`markdown-math-writing`](markdown-math-writing/SKILL.md) | Consistent `$...$` / `$$...$$` math formatting and punctuation in Markdown | Format verification | Cleanly rendered Markdown notes |

## Installation

### 1. Via `skills` CLI

```bash
npx skills add lyuzhenhong/Research-Skills
```

### 2. Via `Research-Trellis` (`research-setup`)

```bash
research-setup init /path/to/your-research-project \
  --skills-source github:lyuzhenhong/Research-Skills
```

### 3. Manual Copy

Copy any `<skill-name>/` directory into your agent's project or global skills folder (e.g. `.agents/skills/`, `.claude/skills/`, `.codex/skills/`, or `.kiro/skills/`).

## Configuration Notes

- **`$RESEARCH_ROOT` (for `research-idea-check` & `research-topic-survey`)**: Set `RESEARCH_ROOT` to your local research workspace directory (or confirm it interactively when prompted).
- **Optional Local OCR**: Both literature skills support an optional local PDF-to-Markdown OCR library (`MinerU-output/` + `<OCR_BATCH_SCRIPT>`), while working out of the box with Inspire, arXiv (including arXiv HTML), and ADS when no local OCR archive is configured.

## Ecosystem

| Repository | Responsibility |
| --- | --- |
| [ResearchTree](https://github.com/lyuzhenhong/ResearchTree) | Methodology docs, templates, and worked example for tree-structured human-agent research |
| [Research-Trellis](https://github.com/lyuzhenhong/Research-Trellis) | Multi-agent task governance, specs, hooks, and cross-session handoffs |
| **Research-Skills** (this repo) | Portable scientific workflow skills |
| [BlackHole-Env-Agent](https://github.com/lyuzhenhong/BlackHole-Env-Agent) | Domain-specific theoretical-physics workflow & evidence-gated CLI prototype |

## License

[MIT](LICENSE)
