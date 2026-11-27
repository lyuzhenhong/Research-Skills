---
name: research-idea-check
description: Evaluate a preliminary theoretical-physics research idea end to end. First position it in the literature (optional local OCR library under $RESEARCH_ROOT plus Inspire, arXiv, and ADS) to judge novelty and collect supporting or constraining evidence; then test its feasibility through a minimal physical model, analytic derivation, and numerical checks, in steps accepted by the researcher; finally write a self-contained feasibility report. Use when the user proposes a specific mechanism, process, or calculation and asks whether it is new or can work, or when resuming an existing Research_report/Research-idea-check_<topic>/ project. For mapping an unfamiliar topic, use research-topic-survey instead.
---

# Research Idea Check

Use this skill to evaluate a preliminary research idea inside a resumable project folder. The goal is a feasibility judgment grounded in physics: can the idea work, under which conditions, and why. The literature step positions the idea; it does not replace the test.

The workflow has three steps:

- **A. Preparation**: search the local OCR library and the web, classify every candidate paper in `ref_list.md`, and settle novelty and the available supporting or constraining evidence.
- **B. Idea Test**: build a minimal physical model, derive the decisive quantities analytically, and add numerical calculations where analysis is not enough. Work in small steps; the researcher accepts each step's result and decides the next step.
- **C. Report**: write a self-contained feasibility report for the researcher.

Step D resumes an existing project. Progress is tracked in `00_status.md`, so that a later session can audit and continue the work.

It is designed for theoretical physics and adjacent research workflows.

## Paths

Configure a local research workspace root via `$RESEARCH_ROOT` (for example `./research-workspace` or a user-specified directory). If `$RESEARCH_ROOT` is unset or does not exist, ask the user for the research root before continuing; a local MinerU OCR library is **optional**—Inspire, arXiv, and ADS work even without local OCR files. Relative paths below are relative to `$RESEARCH_ROOT`.

- PDFs live under the research root. The researcher downloads new PDFs directly into the root.
- The OCR Markdown for `<relative-dir>/<pdf-stem>.pdf` is `MinerU-output/<relative-dir>/<pdf-stem>/<pdf-stem>.md`. For a PDF in the root, it is `MinerU-output/<pdf-stem>/<pdf-stem>.md`.
- `MinerU-output/.mineru-raw/` holds raw duplicates of the OCR Markdown. Exclude it from searches.
- Each idea check has its own project folder: `Research_report/Research-idea-check_<topic_name>/`.

Project folder layout:

```text
Research_report/Research-idea-check_<topic_name>/
├── 00_status.md            # question, progress, pending researcher actions, OCR jobs, session log
├── ref_list.md             # A: categorized reference tables and search provenance
├── ocr-manifest.md         # A: created only when OCR is needed; one PDF path per line
├── idea_test.md            # B: test plan, step list, step records, feasibility judgment
├── derivations.md          # B: model setup, derivations, estimates, numerical-method notes
├── code/                   # B: scripts
├── outputs/<run>/          # B: one folder per important run, each with summary.md
├── requirements.txt        # B: pinned packages used by code/
├── .venv/                  # B: project-local Python environment
├── feasibility_report.md   # C: current feasibility report
└── archive/                # snapshots of superseded B records and report versions
```

Create files and folders only when a step needs them. The project folder may hold Markdown records, code, data, figures, and the virtual environment. It must never contain PDFs or OCR results: PDFs stay under the research root, and OCR results stay in `MinerU-output/`.

## Operating Principles

- Read the workspace before asking questions.
- The researcher accepts results at fixed checkpoints: the question (A1), the literature summary (A3), the test plan (B1), every test step (B2), the feasibility judgment (B3), and the report (C). At each checkpoint, report and wait. Do not run through several steps on your own.
- Search the local OCR library first, then the web, in the fixed order of A2.
- Only the researcher downloads PDFs. Do not download PDF files or save them anywhere. When a paper's full text is needed, list it for the researcher as described in A3.
- The agent may submit MinerU OCR jobs as described in A3. Never print or store the MinerU or ADS API token.
- Never imply a paper was read if only its title, abstract, or citation metadata was inspected. Record the actual reading depth of every paper.
- Never fabricate derivations, runs, outputs, plots, convergence behavior, or numbers. Report only what was actually derived, run and inspected, or read.
- Absence of search results is not proof of novelty. Write "未在本次本地/OCR/联网检索中发现" and record the searches in `ref_list.md`.
- Keep the user's research question central. The goal is a judgment about this idea, not a generic review.
- Do not present an adjacent mechanism as identical to the user's idea. State the exact difference.
- Mark important claims in project files with one of four labels, and keep them apart:
  - `[Established]`: directly supported by a cited paper.
  - `[Computed]`: obtained by a derivation or run carried out in this project that passed the checks in B2. If it relies on inputs adopted from the literature, name them.
  - `[Inferred]`: the agent's reasoning, synthesis, or order-of-magnitude estimate, not yet backed by a completed derivation or run.
  - `[Needs Check]`: still needs OCR, derivation, a run, or source verification.
- Write narrative in project files in Chinese by default, keeping standard English technical terms. `derivations.md` may be written in English. Use concise English for code comments and for new file and folder names.
- Describe citation tracking in the wording common in physics: citers of a paper X are 引用 X 的论文, references of X are X 的参考文献, and citation counts are written as 被引 N 次. Never use 施引 or 施引文献.
- Write math in project Markdown files following the `markdown-math-writing` skill when it is available. Otherwise, use `$...$` inline and `$$...$$` blocks separated from prose by blank lines, put sentence punctuation inside blocks as `\,.` or `\,,`, and write comparisons as `\lt`, `\gt`, `\ll`, `\gg`.

- For research-note and report prose, use the `research-writing` skill when installed. It supplies general rules for scientific structure, derivation exposition, symbols, physical interpretation, and self-contained writing. Keep this skill's evidence labels, report templates, checkpoints, and revision requirements; the workflow also works if `research-writing` is not installed.

## Step 0: Route The Task

1. Confirm that the request is a research-idea check. Typical signals: the user describes a specific mechanism, process, model, or calculation, or asks whether an idea is new, viable, already done, supported, or constrained. If the user mainly wants a map of an unfamiliar topic, suggest the `research-topic-survey` skill instead. If the intent is unclear, ask.
2. Confirm that the research root exists.
3. List existing idea-check projects:

   ```bash
   ROOT="${RESEARCH_ROOT:-.}"
   find "$ROOT/Research_report" -maxdepth 1 -type d -name 'Research-idea-check_*'
   ```

4. Compare the folder names, and the 可检验表述 in each `00_status.md`, with the user's idea:
   - A project for the same idea exists: go to D.
   - A project with a similar name or an overlapping idea exists: ask the user whether it is the same project.
   - No matching project exists: go to A.

## A. Preparation

### A1. Open The Project

1. If the idea is too vague to research, for example when the model, mechanism, or expected result is unclear, ask clarifying questions first.
2. Restate the idea in precise technical language.
3. Rewrite it as a falsifiable question, for example: "Does system X admit a mode or process satisfying condition Y before competing effect Z dominates?"
4. Propose a `topic_name`: short and descriptive, Chinese allowed, no spaces or `/`. Use `-` or `_` as separators.
5. Ask the user to confirm or edit both the falsifiable question and the `topic_name`. Do not start A2 before the user confirms.
6. After confirmation, create `Research_report/Research-idea-check_<topic_name>/` and write `00_status.md` from the template under Templates. Fill in the user's original wording and the confirmed question with today's date, tick A1, and add an entry to 会话记录.

### A2. Literature Search

Search in this fixed order: A2.0 keyword map, A2.1 local OCR, A2.2 web, then A2.3 classification. When a key paper yields new terms, search them locally first, then online.

#### A2.0 Keyword Map

Before searching, build a compact keyword map:

- direct phrases from the user's description;
- synonyms, acronyms, and spelling or hyphenation variants;
- author names and landmark paper titles;
- mechanism names and neighboring mechanisms;
- equation fragments, conditions, symbols, and process labels, written as regex patterns against the LaTeX that OCR Markdown preserves. Examples: the superradiance condition `omega\S{0,4}\s*(<|\\lt)\s*m\s*\\Omega_\{?H`, the Hill stability spacing `2\s*\\sqrt\s*\{?\s*3`, the coupling definition `\\alpha\s*(\\equiv|=)\s*G\s*M\s*\\mu`, and the transition label `211.{0,15}21\{?-1`. Such patterns find papers that describe the same calculation in different words, and they point directly to the equation lines needed for 证据位置. OCR spacing and braces vary, so keep the patterns loose and combine them with mechanism keywords to limit noise;
- contrast terms that separate adjacent but distinct topics.

Use arXiv IDs, PDFs, or papers named by the user as seeds. Record the map under 检索记录 › 关键词图谱 in `ref_list.md`. After reading a key paper, mine its abstract, introduction, conclusion, and references for new terms, and update the map.

#### A2.1 Local OCR Search

Search the OCR Markdown with `rg`:

```bash
ROOT="${RESEARCH_ROOT:-.}"
# matching lines, with line numbers
rg -n -i --glob '*.md' --glob '!**/.mineru-raw/**' 'pattern1|pattern2' "$ROOT/MinerU-output"
# matching files only
rg -l -i --glob '*.md' --glob '!**/.mineru-raw/**' 'pattern' "$ROOT/MinerU-output"
```

Keep the `**/` prefix in exclusion globs. Anchored forms such as `'!.mineru-raw/**'` or `'!MinerU-output/**'` do not match when the search path is absolute.

Then search PDF filenames. This finds papers that have a PDF but no OCR yet:

```bash
rg --files --glob '*.pdf' --glob '!**/MinerU-output/**' "$ROOT" | rg -i 'arxiv-id|author|title-word'
```

Local PDF names follow several conventions, such as `Author et al. - YYYY - Title.pdf` and `<arXiv ID>_<short title>.pdf`. Try the arXiv ID, the first author's surname, and distinctive title words.

Check whether a PDF already has OCR:

```bash
pdf='Detweiler - 1980 - Klein-Gordon equation and rotating black holes.pdf'   # path relative to $ROOT
stem="$(basename "$pdf" .pdf)"; dir="$(dirname "$pdf")"
test -s "$ROOT/MinerU-output/$dir/$stem/$stem.md" && echo "OCR exists" || echo "no OCR"
```

Read the matched OCR files around the hits before classifying, and note line numbers for evidence locations.

#### A2.2 Web Search

Search in this order.

1. **Inspire**, the primary database for high-energy physics and gravitation. Keyword search:

   ```text
   https://inspirehep.net/api/literature?q=<query>&sort=mostcited&size=25&fields=titles,authors.full_name,arxiv_eprints,dois,citation_count,abstracts,control_number
   ```

   URL-encode `q`, with `%20` for spaces and `%22` for quotes. Useful query forms are a quoted phrase `"gravitational molecules"`, a title search `t "..."`, an abstract search `abstracts.value:"..."`, an author search `a Ikeda, Taishi`, and combinations with `and`. `control_number` is the Inspire record ID (recid). Inspire allows 15 requests per 5 seconds per IP address; after an HTTP 429 response, wait at least 5 seconds.

2. **One-hop citation tracking** for every paper, local or online, that a preliminary triage marks as Directly relevant; the labels are finalized in A2.3. First get its recid with `q=arxiv:<arxiv_id>` or `q=doi:<doi>`. Then query, with the same `fields` list:
   - forward, papers citing it: `q=refersto:recid:<recid>&sort=mostcited&size=30`;
   - backward, its references: `q=citedby:recid:<recid>&sort=mostcited&size=30`.

   Always use the recid form. `refersto:arxiv:<arxiv_id>` does not filter correctly and returns unrelated highly cited papers. Classify the papers found this way like any other candidate. Do not track further hops unless the user asks.

3. **arXiv API**, for recent preprints and areas that Inspire covers poorly. It returns metadata only: titles, authors, abstracts, IDs, and dates.

   ```text
   https://export.arxiv.org/api/query?search_query=abs:%22gravitational+molecules%22&sortBy=submittedDate&sortOrder=descending&max_results=25
   ```

   Field prefixes include `ti:`, `abs:`, `au:`, `cat:`, and `all:`, combined with `AND`, `OR`, and `ANDNOT`. The response is Atom XML, which the web fetch tool rejects; use `curl -s`. Make at most one request every three seconds.

4. **ADS**, mainly for astrophysics journals (ApJ, MNRAS, A&A), pre-arXiv literature, and full-text search. The API token is stored in `~/.config/ads/token`. Query with curl and read the token from the file inside the command, so that it never appears in output, logs, or project files:

   ```bash
   ads_query() {
     curl -s -G -H "Authorization: Bearer $(cat ~/.config/ads/token)" \
       --data-urlencode "q=$1" \
       --data-urlencode "fl=title,author,year,bibcode,doi,identifier,citation_count" \
       --data-urlencode "rows=${2:-25}" \
       --data-urlencode "sort=citation_count desc" \
       'https://api.adsabs.harvard.edu/v1/search/query'
   }
   ads_query '=abs:"gravitational molecules"'
   ```

   - Prefix field searches with `=` for an exact phrase: `=abs:"..."`, `=title:"..."`. Without `=`, ADS expands synonyms; `abs:"gravitational molecules"` also returns papers on molecular clouds.
   - `=full:"..."` searches the full text. It finds papers that mention a mechanism only in the body, the discussion, or future work, which is a main source of `Positive evidence`.
   - Citation operators complement the Inspire tracking: `citations(identifier:arXiv:<arxiv_id>)` lists papers citing a paper, and `references(bibcode:<bibcode>)` lists its references. Use `rows=30` with the citation-count sort.
   - The limit is 5000 requests per day; the `X-RateLimit-Remaining` response header shows the remaining quota.
   - If the token file is missing or the API returns HTTP 401, record ADS as skipped in 检索记录 and tell the researcher. The ADS web pages cannot be read with the web fetch tool.

5. **Other databases and journal or publisher pages**. Fill remaining gaps, for example through general web search or Semantic Scholar, and verify bibliographic details on journal or publisher pages.

Deduplicate by arXiv ID, then by DOI. When the same paper is found both locally and online, keep one row with both links.

Record every web query under 检索记录 › 网络检索 with the database, the query string, and the date.

#### A2.3 Classification

Assign every candidate exactly one category:

- **Directly relevant**: discusses the user's idea or mechanism itself, or gives evidence or constraints that bear specifically on it.
- **Adjacent mechanism**: addresses a nearby problem but differs in source, regime, dynamics, outcome, or assumptions.
- **Background**: provides the standard framework, general results, or notation that the check relies on, without bearing specifically on the idea.
- **Likely irrelevant**: keyword match only. Record it briefly to prevent future false positives.

Every Directly relevant paper carries at least one sub-tag and may carry several:

- `Positive evidence`: the paper explicitly says the mechanism may exist or deserves study, performs a partial calculation, or lists it as future work, without fully carrying it out.
- `Negative evidence or constraint`: the paper gives a no-go result, a suppression, a bound, a dominant competing effect, an instability termination, or a constraint on a necessary condition of the idea.
- `Prior realization`: the paper has substantially carried out the idea, with essentially the same mechanism, regime, and observable. This is a collision risk. For a partial overlap, state exactly which parts overlap in 具体情况.

For every sub-tag, write the specific situation (具体情况) and the evidence location: a section name plus OCR line numbers, or 摘要. If no sub-tag fits, reconsider whether the paper belongs in Adjacent mechanism.

Deep-read the Directly relevant and Adjacent mechanism papers that have local OCR first. Read Background papers selectively, unless they control a central formula or definition.

For a Directly relevant or Adjacent mechanism paper without local OCR, read the arXiv HTML full text with the web fetch tool when it exists: `https://arxiv.org/html/<arxiv_id>`. Set 阅读深度 to 全文（其他来源）, and give section and equation numbers as the evidence location. In the fetched text, equations often appear twice, as rendered characters followed by the LaTeX source; read the LaTeX. For long pages, use selective fetches with a section keyword. The paper still enters the 全文获取 table in A3, so that the researcher can decide whether to download it for local OCR.

If a label rests only on the abstract, set 阅读深度 to 摘要 and add `[Needs Check]` to the descriptive column (具体情况 or 与本 idea 的差别).

### A3. ref_list.md And Full Text

1. Write `ref_list.md` from the template under Templates, following its filling rules. Give every paper an ID `R001`, `R002`, … in order of entry, independent of its category. Never reuse or renumber an ID. Once the search and classification are recorded, tick A2 in `00_status.md`.

2. Check full-text availability for every Directly relevant and Adjacent mechanism paper without local OCR, including papers already read through arXiv HTML:
   - First confirm there is no local PDF, using the filename search in A2.1 with the arXiv ID, the first author's surname, and title words.
   - If a local PDF exists, add the paper to the 全文获取 table with status 本地有 PDF 待 OCR, fill in 本地 PDF 文件名, and ask the user whether to submit OCR. No download is needed.
   - Otherwise, add it with status 待下载 and a download link (see Link Rules).

3. Report every 待下载 paper to the user with its ID, citation, category, and download link. Do not filter or prioritize; the user decides what to download. Record the request under 待研究者处理 in `00_status.md`.

4. When the user says the downloads are finished:
   - Look for each PDF in the research root:

     ```bash
     rg --files --max-depth 1 --glob '*.pdf' "$ROOT" | rg -i 'arxiv-id|author|title-word'
     ```

   - If a PDF cannot be found or the match is ambiguous, ask the user.
   - Set the status to 已下载待 OCR and fill in 本地 PDF 文件名.
   - For papers the user decides not to download, set the status to 研究者不下载 and keep the web link. Mark claims that depend on them `[Needs Check]`, unless the full text was read through arXiv HTML.

5. Submit OCR for papers with status 已下载待 OCR, and for 本地有 PDF 待 OCR papers that the user approved:
   - Write `ocr-manifest.md` in the project folder, with one PDF path per line, relative to the research root. For a PDF in the root, the path is just its filename. Lines starting with `#` are treated as comments.
   - Run your configured PDF-to-Markdown OCR batch script (`<OCR_BATCH_SCRIPT>`):

     ```bash
     python3 "<OCR_BATCH_SCRIPT>" \
       --root "$RESEARCH_ROOT" \
       --manifest "$RESEARCH_ROOT/Research_report/Research-idea-check_<topic_name>/ocr-manifest.md"
     ```

   - Always pass the project manifest as an absolute path. Without `--manifest`, the script processes the shared `to-convert.md`, which holds a large backlog. Never use `--init-manifest`: it adds every unconverted PDF in the library to the manifest and then continues into OCR. Use `--force` only when the user asks to reprocess a specific file.
   - The script reads the token from `MINERU_API_TOKEN` or a token file such as `~/.config/mineru/token`. It polls MinerU itself, every 10 seconds, with a 60-minute timeout per batch. Repeated `running` states alone do not mean the job is stuck. If the agent's command timeout is shorter than the job, run the script in the background and follow `MinerU-output/mineru-ocr.log`.
   - Set the statuses to OCR 已提交 and add a row to OCR 作业记录 in `00_status.md`.
   - The script removes successful entries from the manifest and keeps failed or needs_review entries. Diagnose problems with `MinerU-output/mineru-ocr-report.json` and `MinerU-output/mineru-ocr.log`. If the `mineru-ocr` skill is available, follow it for cases not covered here, such as token setup, oversized PDFs, or suspicious output.

6. After OCR finishes:
   - Check that `MinerU-output/<pdf-stem>/<pdf-stem>.md` exists and is not empty.
   - Add the local OCR link to 链接, set 阅读深度 to 全文（本地 OCR）, read the full text, recheck the category and sub-tags, and add evidence line numbers.
   - Set the status to 完成. For a failed or needs_review item, set that status, describe the problem in 备注, and add the item to 待研究者处理 in `00_status.md`.

7. Close step A:
   - Tick A3 in `00_status.md` once every 全文获取 row is 完成 or 研究者不下载, or is 失败 or needs_review with a note in 备注.
   - Append an entry to 会话记录 in `00_status.md`.
   - Report to the user: the number of papers in each category and sub-tag, every `Prior realization` paper, the main `Negative evidence or constraint` papers, a preliminary novelty status (已被实现, 部分重叠, or 未在本次检索中发现), and the items still waiting for the user.
   - Ask whether to start B or to extend the search first.

## B. Idea Test

B tests whether the idea can work under stated conditions. It uses a minimal physical model and analytic derivation first, and numerical calculation where analysis is not enough. It proceeds in small steps: after each step, report the result and wait for the researcher to accept it and choose the next step. B produces working scientific records: `idea_test.md` explains the logic of the tests and `derivations.md` presents the essential reasoning in independently readable form. C later synthesizes these records into a report.

Files, all in the project folder, written from the templates under Templates:

- `idea_test.md`: test plan, step list, step records, and the feasibility judgment.
- `derivations.md`: model setup, derivations, order-of-magnitude estimates, and notes on numerical methods.
- `code/`, `outputs/<run>/`, `requirements.txt`, and `.venv/` when numerical work is needed.

### B1. Test Plan And Minimal Model

Write the plan into the 检验方案 section of `idea_test.md` and the model setup into `derivations.md`. Present both explicitly to the researcher. B2 starts only after the researcher confirms the plan; then tick B1 in `00_status.md`.

1. **Prior realization.** If A found a `Prior realization`, first state exactly how this idea differs from it, and focus the test on the difference. The researcher decides whether to continue.
2. **Claim layers and working assumptions.** Separate three layers: the mechanism exists; the mechanism has the claimed effect; it is realized astrophysically and is observable. State which layer this test reaches, which external constraints are applied now and which are deferred, and which inputs take optimistic values. Ask the researcher when this is unclear; these choices shape the final judgment.
3. **Define C-conditions as scientific questions, not a table of metrics.** First explain in two or three sentences how the falsifiable claim depends on the physical effects, assumptions, and checks in the plan. For each C1, C2, …:
   - **Question and role.** Give it a scientific title and one or two complete sentences answering *what must be true, and why does that matter?* Distinguish a **physical necessity** (failure undermines the claimed mechanism), a **model-applicability assumption** (failure means the current model must change), and a **method/validation check** (failure means the current computation is inconclusive). A model assumption or numerical implementation failing does not by itself refute the physical idea.
   - **Quantity and reasoning.** Define the decisive quantity, its physical meaning, and the reason it answers the question; refer to the model setup for notation rather than inserting unexplained formulas.
   - **Decision rule and consequences.** Give support/failure/unresolved outcomes, physical or empirical boundaries, and separately marked *diagnostic* thresholds; state what each outcome means for the claim, the model, and dependent conditions. Do not turn a convenient numerical cutoff into a physical veto.
   - **Evidence and execution.** Name the relevant S-steps, controls, prior results, and R-IDs.
   Use a short overview table followed by a compact paragraph or list for each C. Avoid multi-paragraph table cells. Split unrelated physical questions; for several jointly necessary tests, explain their dependence. Keep assigned C-IDs stable.
4. **Constraint mapping.** Map every `Negative evidence or constraint` paper in `ref_list.md` to a condition, or state why it does not apply.
5. **Control model.** Define the same system without the mechanism, the quantities held fixed or matched, and why the comparison isolates the claimed effect. Define each outcome metric against its appropriate control. If the control value is zero or nearly zero, do not report an undefined or unstable ratio; use a meaningful difference or a better-justified comparison.
6. **Competing effects.** List the known effects that could change the answer. Their magnitudes are estimated in B2.
7. **Veto conditions.** State which results would essentially rule the idea out.
8. **Model Setup** in `derivations.md`:
   - the system and its degrees of freedom; units and conventions; approximations and their validity ranges; effects deliberately ignored;
   - an input formula table giving, for each formula taken from the literature, its source (R-ID plus equation number or OCR lines), the source's convention, and the convention used here;
   - the physical equations, the dimensionless equations actually solved, and the code parameters, kept separate.

   Keep the model minimal: the mechanism plus the strongest known competing effect. Add complexity only when a conclusion depends on it.
9. **Step list.** Draft the test steps S1, S2, …, ordering them by discriminating power and cost: steps that could decide the outcome cheaply come first, and analytic estimates usually precede numerical work.

### B2. Stepwise Tests

Run each step as one loop:

1. **Open.** In `idea_test.md` and to the researcher, state which condition the step tests, the method, the expected result, which outcome would change the judgment, and the expected cost. An analytic step already in the confirmed plan can start directly. Wait for the researcher's agreement before a run expected to take more than about 30 minutes, a large parameter scan, or installing packages not yet in `requirements.txt`.
2. **Execute.** Derive first: scaling relations, closed forms, parameter dependences, and order-of-magnitude estimates of competing effects, written into `derivations.md`. Follow the derivation-exposition rules below; show decisive transitions instead of asserting them. Analytic results become predictions that the numerical work must reproduce.
3. **Record.** Add a step record to `idea_test.md` from the template: goal and condition, method and settings, run record, checks, a concise finding, physical explanation and consequence for C, limits, and 研究者验收. Link to the derivation instead of pasting its full algebra. Update the condition status.
4. **Report and stop.** In physical language, tell the researcher what the result means for the condition, the current status of all conditions, and the options for the next step with a recommendation. Then wait. Write the researcher's decision and the date into 研究者验收 and into 会话记录 in `00_status.md`. Never fill in 研究者验收 yourself.

When a step shows that a new condition, a model change, or a different question is needed, report it and propose the change; do not widen the scope on your own. Record accepted changes to the test plan in 方案修订记录. A revised falsifiable question also follows the rule in D.

When a step needs new literature, search with the A2 procedure and append the papers to `ref_list.md`.

#### Readable B-Stage Derivations

Apply `research-writing` when installed, especially its Derivation Main Line. Whether or not that skill is present:

- **Lead with the question.** Each substantive section in `derivations.md` starts with what is being derived, why the relation is needed, the assumptions, and which C-condition it tests. Give it a scientific title; the S-number is just a cross-reference.
- **Connect the core equations.** Arrange the argument as starting relation → intermediate identities/approximations → usable working relation → physical meaning. For every decisive nontrivial transition, show the intermediate algebra or derivation, especially cancellations, signs, factors, substitutions, limiting cases, and changes of conventions. “代入可得” cannot replace the step on which the conclusion hinges.
- **Distinguish inputs from new deductions.** Cite borrowed formulas and state conventions. Explain the calculation in the narrative; the input-formula table is for provenance, not a substitute for the reasoning.
- **Return to the scientific judgment.** State which inputs control the output, what the result means physically, how it bears on C, what was checked, and what remains unresolved. Do not present an unverified model assumption as a physical exclusion.
- **Keep the records complementary.** `derivations.md` owns the mathematical argument and its checks; `idea_test.md` owns the scientific question, criteria, concise finding, evidence links, and judgment. Neither is a chronological transcript.
- **Check before researcher review.** Read the derivation without the chat. A reader should be able to reconstruct each decisive link; add the missing reasoning or mark the gap explicitly.

#### Criteria And Proxies

- Derive every pass or fail criterion from the physics of its condition, and state the derivation.
- For every proxy quantity, state what it measures and what it does not.
- A threshold chosen for a test is a diagnostic choice, not an exclusion boundary. Report it as such.
- Do not merge independent conditions into one composite score. Report each condition separately.
- Estimate the magnitude of every competing effect, and state whether it is included or neglected and why. Ablate each included effect.
- Unify conventions before combining formulas from different sources, for example amplitude decay rates against occupation-number decay rates, which differ by a factor of 2. Record the unification in the input formula table.

#### Numerical Work

Environment. Before the first numerical step, check whether the project folder has `.venv`. If not, create it inside the project folder:

```bash
cd "$RESEARCH_ROOT/Research_report/Research-idea-check_<topic_name>"
python3 --version                       # if the default interpreter is old, use a newer python3.x
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install numpy scipy matplotlib   # only the packages this step needs
.venv/bin/python -m pip freeze > requirements.txt
```

If `requirements.txt` already exists, install from it with `.venv/bin/python -m pip install -r requirements.txt`. Before running a script, confirm that its imports succeed in `.venv`. Tell the researcher which interpreter and packages were installed. Do not borrow or modify the environment of another project.

Runs:

- Keep scripts in `code/` with descriptive names, and run them with `.venv/bin/python`.
- Give each important run its own `outputs/<run>/` folder with a descriptive name and a `summary.md` that records the command, parameters, interpreter and key package versions, the output files, and the checks.
- Every numerical result must pass these checks: reproducing an analytic limit, conservation laws or exact solutions where they exist, convergence under tighter resolution or tolerance, and ablation of included effects. State that these checks verify the implementation, not the physical approximations.
- For a parameter map, state which other parameters are fixed or optimized.
- Mark a script that was written but not run as 未测试. For a failed run, record the command, the error, and the next debugging step.
- Run long jobs in the background and follow their logs.

#### Revisions

Project records describe the current state of the work. Record each change once, in the place given below; the working text itself carries no revision history.

- **Additions and clarifications.** Adding a definition, a motivation, or a missing step, rewriting for readability, and answering the researcher's questions: edit the text in place without any annotation, and add one line to 会话记录.
- **Corrections.** When a formula, number, criterion, or conclusion already reported to the researcher turns out to be wrong, replace it with the correct version and update every item that depended on it. In 会话记录, state what was wrong, why, and which items changed. If the step that contains it was already accepted in 研究者验收, also add one sentence to that step's record, such as "此前给出 X，有误，已改为 Y". Do not keep the wrong text in the current file.
- **Withdrawals.** When a criterion, condition, or conclusion is withdrawn, update the condition status and record what was withdrawn and why in 方案修订记录.
- **Snapshots.** Before rewriting or removing content of `idea_test.md` or `derivations.md` that the researcher has already seen, copy the whole file to `archive/<file-stem>_YYYY-MM-DD_HHMM.md`, using the current time from `date '+%Y-%m-%d_%H%M'`. Superseded text lives only in these snapshots. Never delete raw data in `outputs/`; when a run is superseded, keep its folder and add one line to its `summary.md` stating that it is superseded and why.
- **Where things go.** 方案修订记录 holds only changes to the test plan: conditions, criteria, the control model, competing effects, veto conditions, the model setup, and the step list. Everything else goes to 会话记录. A step record always shows the current result of its step, not the history of how it was reached.
- **No revision notes in the text.** Headings and body text of `idea_test.md` and `derivations.md` carry no notes such as "补充于", "更正于", "按研究者意见", or "回应研究者". The only dates are the date in each step-record heading and those in 方案修订记录, 会话记录, 研究者验收, and 最近更新.
- **Pending items.** Remove an item from 待研究者处理 once it is resolved, and record the outcome in 会话记录.

Tick B2 in `00_status.md` when the researcher agrees that the tests are sufficient for a judgment.

### B3. Feasibility Judgment

Write the 可行性判断 section of `idea_test.md`:

- For each condition: 通过, 有条件通过, 未通过, or 未决, with the physical reason and the evidence (step records or R-IDs).
- An overall judgment in two dimensions:
  - 新颖性, from A and updated in B: 已被实现, 部分重叠, or 未在本次检索中发现.
  - 可行性: 可行; 有条件可行, listing the assumptions or parameter regions it depends on; 未决, with the minimal next step that would decide it; or 不可行, naming the failing condition, its physical reason, and the modification that could overturn the verdict.
- The status of each veto condition.

Base the judgment only on completed derivations, completed runs, and papers actually read, and label it accordingly. Present it to the researcher; tick B3 in `00_status.md` after the researcher confirms it.

## C. Report

Write `feasibility_report.md` in the project folder. When a later session changes a conclusion, first copy the old version to `archive/feasibility_report_YYYY-MM-DD_HHMM.md` as in the snapshot rule of B2, then end the new version with a short 修订记录 that states which conclusions changed and why. Make minor corrections in place without a record.

### Reader

The reader is the researcher who proposed the idea and knows the specific research direction, but has not followed the agent's work. Cite standard background of the direction instead of explaining it. Explain everything specific to this project in the report itself: the model, the conventions, the definitions of criteria and proxies, the decisions made with the researcher during B, and every newly introduced symbol. The report must be readable on its own, without the conversation, `idea_test.md`, `derivations.md`, or script names. If it refers to conditions by label, define them in the report.

### Structure

Keep the first three and last three sections fixed. Name the middle sections after the actual physical questions, and keep the number of headings small.

1. **结论摘要**: three to five sentences giving the question, the novelty and feasibility judgments, the decisive physical reason, the key boundary, and the next step or veto condition. Use at most one or two numbers, and only numbers that mark a boundary.
2. **问题与工作假设**: the falsifiable question, the claim layer reached, the working assumptions, and what the report does not claim.
3. **文献定位**: only every `Prior realization`, the key `Positive evidence`, the constraints that the model must answer, and the nearest adjacent mechanisms with their exact differences. Usually no more than five to eight papers. For each, state which condition it bears on, and cite it with its R-ID and a link.
4. **Middle sections**: the physical model, the derivation main line, and the test results organized by condition.
5. **判断汇总**: a table with the columns 条件, 判断, 物理原因, 依据.
6. **下一步与否决条件**.
7. **参考文献与复现索引**: the papers cited in the report, with links, and pointers to `idea_test.md`, `derivations.md`, `code/`, and `outputs/` for reproduction.

### Writing Rules

- **Derivation main line.** Use the core formulas as nodes and arrange the content in node order, filling the gaps between nodes. For each important derivation, state why it is needed, which equations and assumptions it starts from, how the result follows, and what the result means physically. Show the intermediate steps that connect the core formulas; a sequence of quoted equations joined by "由此可得" is not a reconstructed derivation.
- **Symbols.** Define each symbol where it first enters, with its physical meaning, normalization, units or dimensionless status, and sign convention as relevant. A symbol list may help navigation but does not replace these definitions. Use one symbol for one quantity throughout, even when sources reuse a symbol. Use standard terms of the field; define a project-specific or coined term at its first use, and do not carry working shorthand from `idea_test.md` or the conversation into the report.
- **Working relations.** Carry the derivation to usable working relations, so that the reader sees which inputs determine which outputs.
- **Provenance of results.** Keep apart results derived in this project (`[Computed]`), formulas adopted conditionally from the literature, and links not yet closed (`[Needs Check]`). Do not invent missing steps to make the chain look closed.
- **Physical judgment over numbers.** Write each result in the order: what was compared, what was seen, the physical reason, what it shows, and what it does not show. State conclusions as physical arguments in which every quantity is defined and the reason is visible, for example "力矩作用区之外的天体只能靠引力波辐射向内迁移。圆轨道半径满足 $r^4 \propto t_{\mathrm{merge}}-t$，其中 $t_{\mathrm{merge}}$ 是仅靠引力波辐射完成并合所需的时间，所以在力矩维持的时间 $\Delta t \ll t_{\mathrm{merge}}$ 内，这些天体的轨道半径只缩小约 $r\,\Delta t/(4t_{\mathrm{merge}})$，力矩来不及把相距较远的天体聚到一起", not as a raw table followed by a reading of it. Keep raw scan tables in `idea_test.md` and `outputs/`. A figure caption states the physical information the figure carries.
- **Paragraphs.**
  - Put labels on claims, not on every sentence.
  - Open each paragraph with a sentence that states its topic.
  - Leave out process narration such as "本轮", "旧分数", or "脚本中".
  - Do not set up a negation that no one proposed only to turn away from it.
  - Keep derivation, numerical benchmarks, and limitations in separate paragraphs. Collect the remaining gaps briefly at the end of a section instead of interrupting the main line.
- **Formatting.** Write math following the `markdown-math-writing` skill. Choose physics wording by its precise meaning; avoid jargon borrowed from medicine, business, or engineering management, such as "诊断", "处方", "落地", or "抓手".

### Completion Check And Review

Read the report without consulting the B records. Within the report's scope, check that the reader can reconstruct the relations between the core formulas, the assumptions behind them, and the path from model inputs to each stated conclusion. Explain every transition that cannot be followed, or mark it as an open link. Then give the report to the researcher, revise it according to the comments, and tick C in `00_status.md` after the researcher accepts it.

## D. Resume An Existing Project

1. Read, in order, `00_status.md`, `ref_list.md`, `idea_test.md`, `derivations.md`, and `feasibility_report.md`, then the summaries in `outputs/` and the scripts in `code/`. List `archive/`, but read a snapshot only when the current files leave a question open. Read code and data to understand the state, but do not run anything while resuming.
2. If `00_status.md` is missing, reconstruct the progress from the existing files, tell the user, and offer to create `00_status.md` from the template.
3. Recheck every 全文获取 row whose status is not 完成 or 研究者不下载:
   - 待下载: if the PDF is now in the research root, set the status to 已下载待 OCR and fill in 本地 PDF 文件名.
   - 本地有 PDF 待 OCR, 已下载待 OCR, OCR 已提交, 失败, or needs_review: if `MinerU-output/<pdf-stem>/<pdf-stem>.md` now exists, set the status to 完成 and add the local OCR link. Leave 阅读深度 unchanged until the full text is read.
4. Report to the user:
   - the confirmed falsifiable question;
   - the progress of A1 to C;
   - the number of papers in each category, and the key findings, namely the `Prior realization` and `Negative evidence or constraint` papers;
   - the status of each condition in `idea_test.md`, the latest step and its 研究者验收, and the feasibility judgment if one exists;
   - the date of the current `feasibility_report.md`, if any;
   - items waiting for the user, including the status changes from step 3.
5. Ask the user which direction to take. Options include:
   - a supplementary search with new keywords, other databases, or deeper citation tracking;
   - processing pending downloads and OCR, and reading newly available full text as in A3 step 6;
   - revising the falsifiable question;
   - revising the test plan;
   - the next step of B2, or the judgment B3;
   - writing or updating the report C;
   - something else.
6. Keep the records consistent in every session:
   - Do not delete rows from `ref_list.md`. To reclassify a paper, move its row to the new category table and append `（YYYY-MM-DD 由 <原分类> 改归）` to its descriptive column (具体情况, 与本 idea 的差别, 用途, or 排除理由). Give the reason in 会话记录.
   - Keep IDs stable: R-IDs, condition IDs, and step IDs. Number new items upward from the highest existing ID.
   - When the falsifiable question is revised, update 可检验表述, and record the old version, the new version, and the date in 表述修订记录.
   - Change earlier B records only through the revision rule in B2. When a change affects the report, follow the versioning rule in C.
   - Append an entry to 会话记录 in `00_status.md`.

## Templates

### 00_status.md

```markdown
# Research-idea-check：<topic_name>

## 研究想法

- 用户原始表述：
- 可检验表述（用户确认于 YYYY-MM-DD）：
- 表述修订记录：

## 进度

- [ ] A1 立项与表述确认
- [ ] A2 文献检索
- [ ] A3 ref_list.md 与全文获取
- [ ] B1 检验方案与最小模型
- [ ] B2 逐步检验（明细见 idea_test.md）
- [ ] B3 可行性判断
- [ ] C 可行性报告

## 待研究者处理

## OCR 作业记录

| 日期 | manifest | 条目数 | 结果 | 备注 |
|---|---|---|---|---|

## 会话记录

- YYYY-MM-DD：完成了什么；下一步
```

### ref_list.md

```markdown
# Ref list：<topic_name>

> 可检验表述：见 00_status.md
>
> 最近更新：YYYY-MM-DD

## Directly relevant

| ID | 文献 | arXiv / DOI | 子标签 | 具体情况 | 证据位置 | 链接 | 阅读深度 |
|---|---|---|---|---|---|---|---|

## Adjacent mechanism

| ID | 文献 | arXiv / DOI | 机制概要 | 与本 idea 的差别 | 证据位置 | 链接 | 阅读深度 |
|---|---|---|---|---|---|---|---|

## Background

| ID | 文献 | arXiv / DOI | 用途 | 链接 | 阅读深度 |
|---|---|---|---|---|---|

## Likely irrelevant

| ID | 文献 | arXiv / DOI | 排除理由 |
|---|---|---|---|

## 全文获取

| ID | 文献 | 下载链接 | 状态 | 本地 PDF 文件名 | 备注 |
|---|---|---|---|---|---|

## 检索记录

### 关键词图谱

### 本地检索

### 网络检索

### 无命中但影响新颖性判断的检索
```

Filling rules for `ref_list.md`:

- When a Directly relevant paper has several sub-tags, use one row per sub-tag with the same ID.
- 文献: `FirstAuthor et al. YYYY, Short title`. Escape `|` in titles as `\|`.
- arXiv / DOI: the arXiv ID when available, otherwise the DOI.
- 证据位置: a section name plus OCR line numbers, for example `Sec. III，约第 120-135 行`; section and equation numbers for papers read through arXiv HTML; or 摘要.
- 链接: the local OCR link, a web link, or both, following Link Rules.
- 阅读深度: one of 全文（本地 OCR）, 全文（其他来源）, 摘要, 仅元数据. Use 全文（其他来源） for full text read online, such as an arXiv HTML version.
- 全文获取 状态: one of 待下载, 本地有 PDF 待 OCR, 研究者不下载, 已下载待 OCR, OCR 已提交, 完成, 失败, needs_review.
- 检索记录: list the `rg` patterns under 本地检索; the database, query string, and date of each query under 网络检索; and searches that found nothing but matter for the novelty judgment under 无命中但影响新颖性判断的检索.

### idea_test.md

```markdown
# Idea test：<topic_name>

> 可检验表述：见 00_status.md
>
> 最近更新：YYYY-MM-DD

## 检验方案

### 主张层次与工作假设

- 本轮检验到的主张层次：
- 本轮施加的外部约束：
- 后置的约束与问题：
- 取乐观值的输入：

### 检验条件

先用两三句话交代主张成立所需要的物理条件，以及所用模型与计算方法必须通过哪些自洽检查。说明 C 条件之间的逻辑依赖。

| 条件 | 对应的问题 | 对应步骤 | 状态 |
|---|---|---|---|
| C1 <科学标题> | <完整句子：什么必须成立以及为什么> | S1 | 未检验 |

#### C1 <科学标题>

- **检验缘由：** 与研究主张的因果关系和前置假设。
- **决定性物理量：** 定义核心量及其可比的基准；解释为什么它能回答问题。
- **判据及其依据：** 支持、失败和未决分别指什么；注明界限来自物理推导、观测约束还是诊断取值。
- **未满足时的含义：** 分别说明该条件未满足时，会否定物理主张、要求更换模型，还是只能判为当前证据不足；必要时注明对其他 C 的影响。
- **检验安排与来源：** S-步骤、对照与 R-ID。

后续 C 条件采用同一逻辑。总览表只负责导航；推理写在各条件说明中，不要把复杂论证塞进表格单元格。

### 约束文献对应

| R-ID | 约束内容 | 对应条件或不适用理由 |
|---|---|---|

### 对照模型

### 竞争效应

| 效应 | 量级估计 | 纳入/忽略 | 理由 | 消融 |
|---|---|---|---|---|

### 否决条件

### 方案修订记录

## 步骤清单

- [ ] S1 <步骤名>：检验 C<编号>

## 步骤记录

### S1 <步骤名>（YYYY-MM-DD）

- 目标与对应条件：
- 方法与设置：
- 运行记录：
- 检查：
- 核心发现（完整句子先回答本步骤的问题）：
- 物理解释及其对 C 条件的意义（关键证明链接到 derivations.md）：
- 适用范围、未决问题与下一步：
- 研究者验收：

## 可行性判断

### 逐条件判断

| 条件 | 判断 | 物理原因 | 依据 |
|---|---|---|---|

### 总判断

- 新颖性：
- 可行性：
- 否决条件状态：
```

Filling rules for `idea_test.md`:

- Condition IDs are C1, C2, …; step IDs are S1, S2, …. Never reuse or renumber them.
- 必要条件 状态: one of 未检验, 检验中, 通过, 有条件通过, 未通过, 未决.
- 文献依据 and 依据: R-IDs from `ref_list.md`, step IDs, or both.
- 方案修订记录: dated entries for changes to the test plan only; see the revision rule in B2.
- 运行记录: the script, command, and output folder, or 无（解析）.
- 研究者验收: the researcher's decision and the date, written only after the researcher responds.
- 可行性判断 per condition: one of 通过, 有条件通过, 未通过, 未决.

### derivations.md

```markdown
# Derivations：<topic_name>

> 最近更新：YYYY-MM-DD

## 模型

### 系统与自由度

### 单位与约定

### 近似与适用范围

### 有意忽略的效应

### 输入公式

| 编号 | 公式 | 来源 | 原文约定 | 本项目约定 |
|---|---|---|---|---|

### 物理方程、无量纲方程与代码参数

## 推导

### <科学问题或关键关系>（S<步骤号>；检验 C<条件号>）

**问题与目标。** 要推导什么、为什么需要它、它怎样回答 C 条件。

**前提与输入。** 必要的假设、定义、文献公式及约定。

**推导主线。** 从核心方程开始，写出决定性的中间步骤，解释重要的代入、抵消、近似与物理判断。以能用于判断条件的工作关系结束，而非罗列不相连的等式。

**物理意义与条件判断。** 哪些输入控制哪些输出、结论适用在哪个物理范围、对 C 条件意味着什么。

**核查与未决。** 实际进行的检查、依赖的假设和仍需补算的步骤。
```

Filling rules for `derivations.md`:

- 来源: an R-ID plus equation number or OCR lines, or 本项目推导 with the section name.
- In table cells, write `|` inside formulas as `\vert`.
- Head each derivation section with the scientific question or key relation, followed by the corresponding S-step and C-condition. Label major results as `[Computed]` or `[Inferred]` as required by this specialized workflow; the general `research-writing` skill does not require those tags. The suggested prose prompts describe the argument to provide, not mandatory headings to repeat for every short calculation.

## Link Rules

- Link local OCR Markdown with an absolute path in angle brackets, for example:

  ```markdown
  [OCR](</path/to/research-library/MinerU-output/Detweiler - 1980 - Klein-Gordon equation and rotating black holes/Detweiler - 1980 - Klein-Gordon equation and rotating black holes.md>)
  ```

- Keep line numbers out of link targets. Put them in 证据位置 or in plain text after the link. Targets such as `paper.md:800` or `paper.md#L800` are wrong.
- For web links, prefer arXiv abstract pages (`https://arxiv.org/abs/<arxiv_id>`), Inspire records (`https://inspirehep.net/literature/<recid>`), ADS abstract pages, or journal pages.
- For 下载链接 in 全文获取, use `https://arxiv.org/pdf/<arxiv_id>` for arXiv papers, otherwise `https://doi.org/<doi>` or the publisher page.
- In `idea_test.md`, `derivations.md`, and `feasibility_report.md`, cite papers from `ref_list.md` by author, year, and R-ID with a link, for example `Ikeda et al. 2021（R003，[arXiv](https://arxiv.org/abs/2010.00008)）`.
- Link files inside the project folder with relative paths, for example `[summary](outputs/<run>/summary.md)` or `![图注](outputs/<run>/figure.png)`.
