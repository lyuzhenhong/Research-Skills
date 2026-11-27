---
name: research-topic-survey
description: Map an unfamiliar theoretical-physics research field. Identify its anchor papers and their citer neighborhood (optional local OCR library under $RESEARCH_ROOT plus Inspire, arXiv, and ADS), organize the papers by sub-direction and role, and write a field report covering origins, the standard framework, methods, established results, controversies, open directions, and a reading path. Use when the researcher wants to learn or survey a field or topic, or when resuming a Research_report/Topic-survey_<topic>/ project. Does not judge the novelty or feasibility of a specific idea; use research-idea-check for that.
---

# Research Topic Survey

Use this skill to map a research field the researcher does not yet know well. The survey answers five questions: what the field studies, where it came from, what is established, how people calculate, and what remains open. It works inside a resumable project folder.

The survey does not judge a specific idea. Open directions in the report are leads backed by literature evidence, not novelty findings. When the researcher wants to test an idea, use the `research-idea-check` skill; `paper_map.md` from this survey can seed its search.

The workflow has five steps, each recorded in `00_status.md`:

- **S1 Scope**: what the researcher wants from the field, its boundary, the frontier window, and the depth.
- **S2 Anchors**: the papers that define the field and an entry reading.
- **S3 Corpus**: the citer neighborhood of the anchors plus independent keyword searches.
- **S4 Field map**: sub-directions, the role of each paper, and full-text reading.
- **S5 Report**: a self-contained field report.

Step R resumes an existing project. The design follows the field-construction idea of ARC: anchor papers plus their citer neighborhood, split into representative and recent work.

## Paths

Configure a local research workspace root via `$RESEARCH_ROOT` (for example `./research-workspace` or a user-specified directory). If `$RESEARCH_ROOT` is unset or does not exist, ask the researcher for the research root before continuing; a local MinerU OCR library is **optional**—Inspire, arXiv, and ADS work even without local OCR files. Relative paths below are relative to `$RESEARCH_ROOT`.

- PDFs live under the research root. The researcher downloads new PDFs directly into the root.
- The OCR Markdown for `<relative-dir>/<pdf-stem>.pdf` is `MinerU-output/<relative-dir>/<pdf-stem>/<pdf-stem>.md`. For a PDF in the root, it is `MinerU-output/<pdf-stem>/<pdf-stem>.md`.
- `MinerU-output/.mineru-raw/` holds raw duplicates of the OCR Markdown. Exclude it from searches.
- Each survey has its own project folder: `Research_report/Topic-survey_<topic_name>/`.

Project folder layout:

```text
Research_report/Topic-survey_<topic_name>/
├── 00_status.md       # scope, progress, pending researcher actions, OCR jobs, session log
├── paper_map.md       # anchors, sub-directions, paper table, full-text status, search provenance
├── ocr-manifest.md    # created only when OCR is needed; one PDF path per line
├── survey_report.md   # current field report
└── archive/           # superseded report versions
```

Create files and folders only when a step needs them. The project folder must never contain PDFs or OCR results: PDFs stay under the research root, and OCR results stay in `MinerU-output/`.

## Operating Principles

- Read the workspace before asking questions.
- The researcher confirms the scope (S1), the anchors (S2), the field map (S4), and the report (S5). At each checkpoint, report and wait.
- Search the local OCR library first, then the web.
- Only the researcher downloads PDFs. Do not download PDF files or save them anywhere. When a paper's full text is needed, list it for the researcher as described in S4.
- The agent may submit MinerU OCR jobs as described in S4. Never print the MinerU or ADS API token or copy it into any file.
- Never imply a paper was read if only its title, abstract, or citation metadata was inspected. Record the actual reading depth of every paper.
- Absence of search results is not proof that a question is unstudied. Write "未在本次检索语料中发现" unless a systematic search supports a stronger statement, and never write "完全未被研究" or "领域空白" on the basis of an ordinary survey.
- Do not rank research topics or propose candidate projects. Report open directions as evidence-backed leads.
- Mark important claims in project files with one of three labels, and keep them apart:
  - `[Established]`: directly supported by a cited paper.
  - `[Inferred]`: the agent's reasoning, synthesis, or judgment.
  - `[Needs Check]`: still needs OCR, reading, or source verification.
- Write narrative in project files in Chinese by default, keeping standard English technical terms. Use English for new file and folder names.
- Use the wording common in physics when talking to the researcher and in project files:
  - Anchors are 锚点论文. At the first mention in each session, explain them in one sentence: the few papers, confirmed by the researcher in S2, whose citing papers form the main corpus of the survey. Keep them distinct from the seed papers the researcher supplied in S1.
  - Citers of a paper X are 引用 X 的论文; frontier citers are 近期引用锚点论文的论文. References of X are X 的参考文献.
  - Citation counts are written as 被引 N 次, for example "Merritt 2004（被引 205 次）".
  - The frontier window is 前沿时间窗口. At the first mention in each session, explain that it limits only the search for 近期引用锚点论文的论文, and that older work enters the corpus through the other searches.
  - Never use 施引, 施引文献, or 引用邻域. When combining counts across anchors, say whether a number is a sum or a deduplicated union.
- Write math in project Markdown files following the `markdown-math-writing` skill when it is available. Otherwise, use `$...$` inline and `$$...$$` blocks separated from prose by blank lines, put sentence punctuation inside blocks as `\,.` or `\,,`, and write comparisons as `\lt`, `\gt`, `\ll`, `\gg`.

- For research-note and report prose, use the `research-writing` skill when installed. It supplies general rules for scientific structure, derivation exposition, symbols, physical interpretation, and self-contained writing. Keep this skill's evidence labels, report templates, checkpoints, and revision requirements; the workflow also works if `research-writing` is not installed.

## Step 0: Route The Task

1. Confirm that the request is a field survey. Typical signals: the researcher names a topic, field, phenomenon, or seed paper and wants to understand the literature around it. If the researcher instead describes a specific mechanism or calculation and asks whether it is new or can work, suggest the `research-idea-check` skill. If the intent is unclear, ask.
2. Confirm that the research root exists.
3. List existing surveys:

   ```bash
   ROOT="${RESEARCH_ROOT:-.}"
   find "$ROOT/Research_report" -maxdepth 1 -type d -name 'Topic-survey_*'
   ```

4. Compare the folder names, and the 调研范围 in each `00_status.md`, with the request:
   - A survey of the same field exists: go to R.
   - A survey with a similar name or an overlapping field exists: ask the researcher whether it is the same project.
   - No matching survey exists: go to S1.

## S1. Scope

1. Clarify with the researcher:
   - the topic, field, or seed papers;
   - what the researcher wants from the field, for example an entry map before starting work, the state of a sub-direction, or the methods in use;
   - the boundary: which neighboring topics are included and which are excluded;
   - the frontier window, by default the five years before today;
   - the depth: an entry map, or a detailed survey.
2. Propose a `topic_name`: short and descriptive, Chinese allowed, no spaces or `/`. Use `-` or `_` as separators.
3. After the researcher confirms the scope and the `topic_name`, create `Research_report/Topic-survey_<topic_name>/` and write `00_status.md` from the template under Templates. Record the frontier window as explicit dates. Tick S1 and add an entry to 会话记录.

## S2. Anchors

Anchors define the field for this survey: their citers form the main corpus in S3. An entry reading gives the researcher a first paper or review to read.

1. Build a compact keyword map:
   - direct phrases from the request, synonyms, acronyms, and spelling variants;
   - names of the central objects, mechanisms, and methods of the field;
   - author names and landmark titles;
   - contrast terms that separate neighboring fields;
   - where useful, regex patterns for characteristic equations or labels as they appear in the LaTeX of OCR Markdown.

   Record it under 检索记录 › 关键词图谱 in `paper_map.md`.
2. Collect 3 to 10 anchor candidates with the local and web searches described in S3: the papers that named or defined the field, important precursors, landmark results, and reviews or lecture notes. For each candidate, record the title, first public date, citation count, a short evidence excerpt, and a proposed role in the 锚点论文 table.
3. Weigh citation counts as follows:
   - Read citation counts only relative to the age and size of the field; they rank candidates, they do not qualify them.
   - Papers above about 1000 citations are often broad parent-field papers or general reviews. Lower their weight as anchors, because their citers span far more than the field. Keep them as reviews or background in the paper table.
   - Papers below about 1000 citations that are highly cited within the field are the first candidates for anchors and representative papers.
   - Never exclude a paper for low citations. A sub-direction that formed recently, or a mechanism expected long ago but computed only recently, can have few citations. For example, accretion of self-interacting dark matter onto black holes had long been expected to be a strong candidate for seeding supermassive black holes, but numerical simulations of it appeared only recently. Judge such papers by their content: whether they define, first compute, or first simulate the central object of the field.
4. Recognize reviews and lecture notes from their titles (review, lectures, primer, introduction) and venues (for example Living Reviews in Relativity or Physics Reports). Inspire query filters do not reliably select reviews.
5. Propose one to three anchors and one entry reading, with reasons. After the researcher confirms them, mark them in the 锚点论文 table, keep the unselected candidates with their reasons, and tick S2.

## S3. Corpus

Collect the corpus in this order. Record every search under 检索记录.

1. **Local OCR library.** Search the OCR Markdown and the PDF filenames with `rg`:

   ```bash
   ROOT="${RESEARCH_ROOT:-.}"
   # matching lines, with line numbers
   rg -n -i --glob '*.md' --glob '!**/.mineru-raw/**' 'pattern1|pattern2' "$ROOT/MinerU-output"
   # matching files only
   rg -l -i --glob '*.md' --glob '!**/.mineru-raw/**' 'pattern' "$ROOT/MinerU-output"
   # PDFs, including those without OCR
   rg --files --glob '*.pdf' --glob '!**/MinerU-output/**' "$ROOT" | rg -i 'arxiv-id|author|title-word'
   ```

   Keep the `**/` prefix in exclusion globs; anchored forms such as `'!.mineru-raw/**'` do not match when the search path is absolute. Local PDF names follow several conventions, such as `Author et al. - YYYY - Title.pdf` and `<arXiv ID>_<short title>.pdf`. Check whether a PDF already has OCR:

   ```bash
   pdf='Detweiler - 1980 - Klein-Gordon equation and rotating black holes.pdf'   # path relative to $ROOT
   stem="$(basename "$pdf" .pdf)"; dir="$(dirname "$pdf")"
   test -s "$ROOT/MinerU-output/$dir/$stem/$stem.md" && echo "OCR exists" || echo "no OCR"
   ```

2. **Inspire citer neighborhood** of each anchor. First get the anchor's recid with `q=arxiv:<arxiv_id>` or `q=doi:<doi>`; `control_number` is the recid. Then run three queries per anchor:

   ```bash
   inspire_query() {   # $1 = query, $2 = sort (mostcited | mostrecent), $3 = page size
     curl -s -G --max-time 30 \
       --data-urlencode "q=$1" \
       --data-urlencode "sort=${2:-mostcited}" \
       --data-urlencode "size=${3:-50}" \
       --data-urlencode "fields=titles,authors.full_name,arxiv_eprints,dois,citation_count,earliest_date,abstracts,control_number" \
       'https://inspirehep.net/api/literature'
   }
   inspire_query 'refersto:recid:<recid>' mostcited                         # representative citers
   inspire_query 'refersto:recid:<recid> and de >= <window-start>' mostrecent # frontier citers
   inspire_query 'citedby:recid:<recid>' mostcited                          # the anchor's references
   ```

   - The frontier query uses the start date of the frontier window, for example `de >= 2021-10-25`. It catches recent work that has not yet accumulated citations.
   - Always use the recid form. `refersto:arxiv:<arxiv_id>` does not filter correctly and returns unrelated highly cited papers.
   - The response field `hits.total` gives the full size of each set; record it. Use `page=2`, `page=3`, … when a set is larger than one page and the depth requires it.
   - Inspire allows 15 requests per 5 seconds per IP address; after an HTTP 429 response, wait at least 5 seconds.

3. **Inspire keyword searches** without anchors, sorted both by citations and by date. They find lines of work that do not cite the anchors. Useful query forms are a quoted phrase `"gravitational molecules"`, a title search `t "..."`, an abstract search `abstracts.value:"..."`, an author search `a Ikeda, Taishi`, and combinations with `and`.

4. **arXiv API**, for recent preprints and areas that Inspire covers poorly. It returns metadata only.

   ```text
   https://export.arxiv.org/api/query?search_query=abs:%22gravitational+molecules%22&sortBy=submittedDate&sortOrder=descending&max_results=25
   ```

   The response is Atom XML, which the web fetch tool rejects; use `curl -s`. Make at most one request every three seconds.

5. **ADS**, mainly for astrophysics journals (ApJ, MNRAS, A&A), pre-arXiv literature, and full-text search. The token is stored in `~/.config/ads/token`; read it inside the command so that it never appears in output, logs, or project files:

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

   Prefix field searches with `=` for an exact phrase; without it, ADS expands synonyms. `=full:"..."` searches full text. `citations(identifier:arXiv:<arxiv_id>)` and `references(bibcode:<bibcode>)` complement the Inspire neighborhood. The limit is 5000 requests per day. If the token file is missing or the API returns HTTP 401, record ADS as skipped and tell the researcher.

6. **Other sources.** Fill remaining gaps through general web search, Semantic Scholar, or journal and publisher pages, and verify bibliographic details there.

Deduplicate by arXiv ID, then by DOI. When the same paper is found locally and online, keep one row with both links. Screen titles and abstracts; for an entry map, screening a few dozen to about a hundred candidates is usually enough. Tick S3 when the corpus and its provenance are recorded.

## S4. Field Map

1. **Sub-directions.** Group the corpus into sub-directions by physical question or method, not by keyword. For each, record the central physical question, the main methods, representative papers, and a development status. A sub-direction found only through keyword searches, outside the anchors' citers, is often an independent line of work; note it.
2. **Paper table.** Give every paper an ID `P001`, `P002`, … in order of entry, and never reuse or renumber an ID. Assign each paper one sub-direction, or 无, and exactly one role:
   - **奠基**: named or defined the field or one of its central objects.
   - **综述/入门**: a review, lecture notes, or a pedagogical paper.
   - **方法**: introduced or established a calculational, numerical, or observational method used across the field.
   - **标志性结果**: a result that later work builds on or tests.
   - **前沿**: recent work that defines the current edge of a sub-direction.
   - **约束/观测**: an observational bound, a no-go result, or a consistency constraint.
   - **争议**: a paper whose result is disputed, or that disputes another result.
   - **邻近领域**: work from a neighboring field that the survey relies on or must distinguish.
   - **无关**: keyword match only, recorded briefly to prevent future false positives.

   Write a one-sentence contribution for every paper except 无关 ones.
3. **Reading.** Deep-read the anchors, the entry reading, the landmark results, and the frontier papers that define each sub-direction. Read the rest at abstract depth unless the depth agreed in S1 requires more.
   - Prefer local OCR. Note section names and OCR line numbers as evidence locations.
   - Without local OCR, read the arXiv HTML full text with the web fetch tool when it exists: `https://arxiv.org/html/<arxiv_id>`. Set 阅读深度 to 全文（其他来源）, and give section and equation numbers as the evidence location. Equations often appear twice in the fetched text, as rendered characters followed by the LaTeX source; read the LaTeX. For long pages, use selective fetches with a section keyword.
4. **Full text.** Add every paper selected for deep reading that lacks local OCR to the 全文获取 table, including papers read through arXiv HTML:
   - First confirm there is no local PDF with the filename search in S3.
   - If a local PDF exists, set the status to 本地有 PDF 待 OCR and ask the researcher whether to submit OCR.
   - Otherwise, set the status to 待下载 with a download link, and report all such papers to the researcher without filtering; the researcher decides what to download. Record the request under 待研究者处理 in `00_status.md`.
   - When the researcher says the downloads are finished, find each PDF with `rg --files --max-depth 1 --glob '*.pdf' "$ROOT" | rg -i 'arxiv-id|author|title-word'`, set the status to 已下载待 OCR, and fill in 本地 PDF 文件名. Ask when a match is missing or ambiguous. For papers the researcher does not download, set the status to 研究者不下载.
5. **OCR.** Write `ocr-manifest.md` in the project folder, with one PDF path per line relative to the research root, and run your configured PDF-to-Markdown OCR batch script (`<OCR_BATCH_SCRIPT>`):

   ```bash
   python3 "<OCR_BATCH_SCRIPT>" \
     --root "$RESEARCH_ROOT" \
     --manifest "$RESEARCH_ROOT/Research_report/Topic-survey_<topic_name>/ocr-manifest.md"
   ```

   - Always pass the project manifest as an absolute path. Without `--manifest`, the script processes the shared `to-convert.md`, which holds a large backlog. Never use `--init-manifest`: it adds every unconverted PDF in the library and then continues into OCR. Use `--force` only when the researcher asks to reprocess a specific file.
   - The script polls MinerU every 10 seconds with a 60-minute timeout per batch; repeated `running` states alone do not mean the job is stuck. Run it in the background when the agent's command timeout is shorter, and follow `MinerU-output/mineru-ocr.log`.
   - Set the statuses to OCR 已提交 and add a row to OCR 作业记录 in `00_status.md`. The script removes successful entries from the manifest and keeps failed or needs_review entries; diagnose them with `MinerU-output/mineru-ocr-report.json` and the log. If the `mineru-ocr` skill is available, follow it for cases not covered here.
   - After OCR finishes, check that the OCR Markdown exists and is not empty, add the local link, read the full text, update the role and evidence location, and set the status to 完成. For a failed or needs_review item, describe the problem in 备注 and add it to 待研究者处理.
6. **Checkpoint.** Report to the researcher: the sub-directions with their questions and status, the number of papers per role, the pending downloads and OCR, and any sub-direction that seems thin or missing. Revise the map according to the researcher's comments, then tick S4.

## S5. Report

Write `survey_report.md` in the project folder. When a later session changes the picture of the field, first move the old version to `archive/survey_report_YYYY-MM-DD.md`, dated by the old version, then end the new version with a 修订记录 that states what changed and why. Make minor corrections in place.

### Reader

The reader is the researcher who requested the survey: familiar with the broader discipline, but not yet with this field. Explain the field-specific concepts, quantities, conventions, and jargon in the report. The report must be readable on its own, without the conversation or `paper_map.md`.

### Structure

Keep the first two and the last two sections fixed. The middle sections may be merged or renamed to fit the field, and the number of headings stays small.

1. **领域概览**: what the field studies, its central physical questions, and its boundary with neighboring fields. Two short paragraphs at most.
2. **起源与发展脉络**: the founding work, the main turning points in time order, and how the sub-directions branched off.
3. **核心物理图像与标准框架**: the central objects, the key quantities and their parameter ranges, and the standard results that later work assumes.
4. **方法与工具**: each established method with its range of validity, its main approximations, and representative papers.
5. **已确立的结果**: for each established result, what was shown, by whom, and under which assumptions; the typical form of a strong paper in that line (observable, controlled setup, first calculation, validation limits); and what would count only as repackaging, such as parameter scans, notation changes, or restating known limits.
6. **争议、约束与张力**: disputed results, observational bounds, no-go results, and tensions between lines of work.
7. **开放方向**: each direction with the gap, the evidence that it is open (papers that state it as open or as future work, or combinations absent from the searched corpus), and why it matters physically. Do not rank the directions or turn them into project proposals. State that they are leads whose novelty is unchecked, to be tested with `research-idea-check`.
8. **阅读路线**: the order in which to read the entry reading, the method papers, the landmark results, and the frontier papers, with one line per paper on what to take from it.
9. **证据质量提示与检索范围**: the limits of the survey, such as a field dominated by one group, results without independent confirmation, an anchor that is itself a review, a frontier made of recent low-cited papers, sub-directions covered only at abstract depth, or databases skipped. Close with a pointer to `paper_map.md` for the full paper list and search provenance.

### Writing Rules

- **Organize by physics.** Arrange the content by physical question and sub-direction, not paper by paper. A paragraph states what the field knows about a question and cites the papers that show it.
- **Standard framework as a chain.** In the framework section, use the core formulas as nodes and arrange them in the order a reader needs them, filling the gaps between nodes. For each core formula, state what it describes, which assumptions it rests on, and what it means physically. Derive only as far as needed to read the field's papers; cite the source for longer derivations.
- **Symbols.** Define each symbol where it first enters, with its physical meaning, normalization, units or dimensionless status, and sign convention as relevant. Use one symbol for one quantity throughout, even when sources use different notation; note the main notational variants once, because the reader will meet them in the papers.
- **Physical summary over numbers.** State results as physical statements with the conditions under which they hold. Give a number only when it marks a boundary or a scale the reader needs. Do not copy tables of values from papers. A figure caption states the physical information the figure carries.
- **Selective citation.** Cite the representative papers for each statement, usually one to three, with their P-ID and a link. The full list lives in `paper_map.md`.
- **Paragraphs.**
  - Put labels on claims, not on every sentence. Statements of what papers show are `[Established]`; the agent's synthesis, such as the grouping into sub-directions or the identification of a gap, is `[Inferred]`.
  - Open each paragraph with a sentence that states its topic.
  - Leave out process narration about how the survey was carried out, except in the last section.
  - Do not set up a negation that no one proposed only to turn away from it.
- **Formatting.** Write math following the `markdown-math-writing` skill. Choose physics wording by its precise meaning; avoid jargon borrowed from medicine, business, or engineering management, such as "诊断", "处方", "落地", or "抓手".

### Completion Check And Review

Read the report without consulting `paper_map.md`. Check that the reader can name the field's central questions, its key quantities and standard results, its main methods, what is established and what is open, and which papers to read first. Then give the report to the researcher, revise it according to the comments, and tick S5 in `00_status.md` after the researcher accepts it.

## R. Resume An Existing Survey

1. Read, in order, `00_status.md`, `paper_map.md`, `survey_report.md`, and `archive/`.
2. If `00_status.md` is missing, reconstruct the progress from the existing files, tell the researcher, and offer to create it from the template.
3. Recheck every 全文获取 row whose status is not 完成 or 研究者不下载: if the PDF is now in the research root, set 已下载待 OCR; if the OCR Markdown now exists, set 完成 and add the local link. Leave 阅读深度 unchanged until the full text is read.
4. Report to the researcher: the scope, the progress of S1 to S5, the anchors, the sub-directions with their paper counts, the date of the current report, and the items waiting for the researcher.
5. Ask which direction to take. Options include:
   - extending a sub-direction or adding an anchor;
   - moving the frontier window forward and rerunning the frontier queries;
   - processing pending downloads and OCR, and deep-reading newly available papers;
   - revising the scope;
   - writing or updating the report;
   - something else.
6. Keep the records consistent in every session:
   - Do not delete rows from `paper_map.md`. To change a paper's role or sub-direction, update its row and append `（YYYY-MM-DD 由 <原角色或子方向> 改）` to its 一句话贡献; give the reason in 会话记录.
   - Keep P-IDs stable and number new papers upward from the highest existing ID.
   - Record scope changes in 范围修订记录, including a moved frontier window.
   - When a change affects the report, follow the versioning rule in S5.
   - Append an entry to 会话记录 in `00_status.md`.

## Templates

### 00_status.md

```markdown
# Topic-survey：<topic_name>

## 调研范围

- 研究者原始表述：
- 研究者希望获得：
- 领域边界（包含 / 排除）：
- 前沿时间窗口：YYYY-MM-DD 至 YYYY-MM-DD
- 调研深度：入门地图 / 详细调研
- 范围确认日期：
- 范围修订记录：

## 进度

- [ ] S1 调研范围
- [ ] S2 锚点论文
- [ ] S3 文献语料
- [ ] S4 领域地图与全文获取
- [ ] S5 领域报告

## 待研究者处理

## OCR 作业记录

| 日期 | manifest | 条目数 | 结果 | 备注 |
|---|---|---|---|---|

## 会话记录

- YYYY-MM-DD：完成了什么；下一步
```

### paper_map.md

```markdown
# Paper map：<topic_name>

> 调研范围：见 00_status.md
>
> 最近更新：YYYY-MM-DD

## 锚点论文

| ID | 文献 | arXiv / DOI | 首次公开 | 被引次数 | 类型 | 选择理由 |
|---|---|---|---|---|---|---|

## 子方向

| 子方向 | 核心物理问题 | 主要方法 | 代表文献 | 发展状态 |
|---|---|---|---|---|

## 论文

| ID | 文献 | arXiv / DOI | 首次公开 | 被引次数 | 子方向 | 角色 | 一句话贡献 | 证据位置 | 链接 | 阅读深度 |
|---|---|---|---|---|---|---|---|---|---|---|

## 全文获取

| ID | 文献 | 下载链接 | 状态 | 本地 PDF 文件名 | 备注 |
|---|---|---|---|---|---|

## 检索记录

### 关键词图谱

### 本地检索

### 网络检索

### 被引次数与时间窗口
```

Filling rules for `paper_map.md`:

- 锚点论文 lists every anchor candidate from S2. 类型: one of 锚点论文, 入门读物, 候选（未选）. Give the reason for every choice, including unselected candidates.
- 子方向: name each sub-direction `L1 <short name>`, `L2 <short name>`, …, and use the same labels in the 论文 table. 发展状态: one of 新兴, 活跃, 成熟, 停滞.
- 论文 子方向: a sub-direction label, or 无. 角色: one of 奠基, 综述/入门, 方法, 标志性结果, 前沿, 约束/观测, 争议, 邻近领域, 无关.
- 文献: `FirstAuthor et al. YYYY, Short title`. Escape `|` in titles as `\|`.
- arXiv / DOI: the arXiv ID when available, otherwise the DOI.
- 首次公开 and 被引次数: from Inspire `earliest_date` and `citation_count`, or from ADS; note the date the counts were read under 被引次数与时间窗口.
- 证据位置: a section name plus OCR line numbers, section and equation numbers for arXiv HTML, or 摘要.
- 链接: the local OCR link, a web link, or both, following Link Rules.
- 阅读深度: one of 全文（本地 OCR）, 全文（其他来源）, 摘要, 仅元数据.
- 全文获取 状态: one of 待下载, 本地有 PDF 待 OCR, 研究者不下载, 已下载待 OCR, OCR 已提交, 完成, 失败, needs_review.
- 检索记录: the `rg` patterns under 本地检索; the database, query string, total hits, and date of each query under 网络检索; and the frontier window and citation-count reading date under 被引次数与时间窗口.

## Link Rules

- Link local OCR Markdown with an absolute path in angle brackets, for example:

  ```markdown
  [OCR](</path/to/research-library/MinerU-output/Detweiler - 1980 - Klein-Gordon equation and rotating black holes/Detweiler - 1980 - Klein-Gordon equation and rotating black holes.md>)
  ```

- Keep line numbers out of link targets. Put them in 证据位置 or in plain text after the link. Targets such as `paper.md:800` or `paper.md#L800` are wrong.
- For web links, prefer arXiv abstract pages (`https://arxiv.org/abs/<arxiv_id>`), Inspire records (`https://inspirehep.net/literature/<recid>`), ADS abstract pages, or journal pages.
- For 下载链接 in 全文获取, use `https://arxiv.org/pdf/<arxiv_id>` for arXiv papers, otherwise `https://doi.org/<doi>` or the publisher page.
- In `survey_report.md`, cite papers by author, year, and P-ID with a link, for example `Ikeda et al. 2021（P003，[arXiv](https://arxiv.org/abs/2010.00008)）`.
