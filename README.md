<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v3/hero-dark.svg">
  <img src="assets/v3/hero-light.svg" alt="Saba Azadegan, independent researcher and developer in Lisbon. I test how AI models review structural engineering, and measure where they go wrong. MSc in Civil Engineering - Structural Engineering and MSc in Business." width="100%">
</picture>
</p>

I write structural engineering review tasks from realistic project documents, run current AI models on them, and grade every answer item by item against an answer key checked against the adopted code. The harness is open source, and the results are in three papers under review. I also contribute to open-source engineering and AI tools: a usage example merged into fib structuralcodes, an evaluation example merged into the Liquid AI cookbook, closed-form reference values merged into IfcOpenShell's analysis models, and pull requests to pyOMA2 and OpenEnv.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v3/stats-dark.svg">
  <img src="assets/v3/stats-light.svg" alt="Results: 0 of 42 trials passed on six structural review tasks with four current models; 13 of 42 passed with the cited standards to look up; 58 of 60 final model runs failed my tasks for AI training; 4 sole-author papers, 1 accepted and 3 under review; 1 usage example merged into fib structuralcodes." width="100%">
</picture>
</p>

<p align="center">
<a href="#at-a-glance">At a glance</a> · <a href="#open-source">Open-source contributions</a> · <a href="#storyline">Storyline</a> · <a href="#ai-evaluation">AI evaluation</a> · <a href="#papers">Papers</a> · <a href="#engineering-background">Engineering background</a> · <a href="#blockchain">Blockchain summer school</a> · <a href="#toolkit-and-courses">Toolkit and courses</a> · <a href="#repositories">Repositories</a> · <a href="#contact">Contact</a>
</p>

<a id="at-a-glance"></a>

## <img src="assets/v3/tag-G-002.svg" alt="Sheet G-002" height="24"> At a glance

<table>
<tr><td><b>Who</b></td><td>Saba Azadegan, independent researcher and developer in Lisbon, Portugal</td></tr>
<tr><td><b>Core work</b></td><td>AI evaluation for structural engineering, since August 2026</td></tr>
<tr><td><b>What I do</b></td><td>I write expert review tasks from realistic reinforced concrete project documents, run Claude and Gemini models on them, and grade each answer item by item against my key</td></tr>
<tr><td><b>Start here</b></td><td><a href="https://github.com/sabaazdn73/expert-eval-harness">expert-eval-harness</a>, then the <a href="#open-source">open-source contributions</a>, the <a href="#team-review">team review</a> and the <a href="#papers">papers</a></td></tr>
<tr><td><b>Results</b></td><td>0 of 42 trials passed on six review tasks; 13 of 42 with the cited standards to look up; 58 of 60 final model runs failed the review tasks I designed for DataAnnotation</td></tr>
<tr><td><b>Papers</b></td><td>Four sole-author papers: one accepted at the IFABS 2026 London Conference (<a href="https://github.com/sabaazdn73/financial-damage-detection-index">Financial Damage Detection Index</a>), one abstract accepted at ISEC-2027, and two under review at TAIS 2027 and EG-ICE 2027</td></tr>
<tr><td><b>Open source</b></td><td>Merged: a usage example in <a href="https://github.com/fib-international/structuralcodes/pull/396">fib structuralcodes</a>, an evaluation example in the <a href="https://github.com/Liquid4All/cookbook/pull/161">Liquid AI cookbook</a>, <a href="https://github.com/IfcOpenShell/analysis-models/pull/8">reference values</a> for a structural analysis model in IfcOpenShell, and the listing of expert-eval-harness in <a href="https://github.com/Vvkmnn/awesome-ai-eval/pull/87">awesome-ai-eval</a> (December 2026). Open: three pull requests to <a href="https://github.com/dagghe/pyOMA2/pulls?q=author%3Asabaazdn73">pyOMA2</a> and <a href="https://github.com/dagghe/pyOMA2/issues/62">a bug report</a>, and a pull request to <a href="https://github.com/openenv/OpenEnv/pull/1808">OpenEnv</a>. Listed: expert-eval-harness in <a href="https://github.com/slavakurilyak/awesome-ai-agents/blob/main/catalog/categories/evaluation-frameworks.md">awesome-ai-agents</a> and <a href="https://github.com/Vvkmnn/awesome-ai-eval">awesome-ai-eval</a>; the Open Structural BIM Course submitted to <a href="https://github.com/QuantumNovice/awesome-civil-engineering/pull/80">awesome-civil-engineering</a>. <a href="#open-source">Details</a></td></tr>
<tr><td><b>Education</b></td><td>MSc in Civil Engineering - Structural Engineering, Kharazmi University (2021); MSc in Business, Católica Lisbon (2026); BSc in Civil Engineering, Azad University (2016)</td></tr>
<tr><td><b>CV</b></td><td><a href="https://github.com/sabaazdn73/sabaazdn73/tree/main/cv">My CV</a> in Markdown, HTML and PDF, a <a href="https://claude.ai/artifact/JLwnJnxrruLnH2ggXPExnt">visual CV</a> and a <a href="https://sabaazdn73.github.io/">research portfolio</a></td></tr>
<tr><td><b>For AI agents</b></td><td><a href="https://github.com/sabaazdn73/sabaazdn73/blob/main/llms.txt">llms.txt</a>: this profile as plain text, with every link</td></tr>
</table>

<a id="open-source"></a>

## <img src="assets/v3/tag-S-301.svg" alt="Sheet S-301" height="24"> Open-source contributions

In short: four pull requests merged, five open, expert-eval-harness listed in two curated lists (awesome-ai-agents and awesome-ai-eval), and structural checks for IfcOpenShell's analysis models.

| Project | What I sent | Status |
|---|---|---|
| [fib structuralcodes](https://github.com/fib-international/structuralcodes) | Pull request [#396](https://github.com/fib-international/structuralcodes/pull/396): a usage example for the limit axial load at a given eccentricity | Merged, 9 December 2026 |
| fib structuralcodes | Review comments on pull requests [#343](https://github.com/fib-international/structuralcodes/pull/343) and [#347](https://github.com/fib-international/structuralcodes/pull/347), which add ACI 318-19 and ACI 318-25 | Those pull requests are open |
| [pyOMA2](https://github.com/dagghe/pyOMA2) | Pull request [#60](https://github.com/dagghe/pyOMA2/pull/60): a fix for the interactive mode selection, with 11 tests | Open |
| pyOMA2 | Pull request [#61](https://github.com/dagghe/pyOMA2/pull/61): documentation of the SHIFT + click mode selection | Open |
| pyOMA2 | Bug report [#62](https://github.com/dagghe/pyOMA2/issues/62) and pull request [#63](https://github.com/dagghe/pyOMA2/pull/63): a fix for multi-setup SSI with a model-order step above 1, where the stabilisation chart showed models at the wrong order, with 2 tests | Open |
| [OpenEnv](https://github.com/openenv/OpenEnv) | Pull request [#1808](https://github.com/openenv/OpenEnv/pull/1808): a structural review environment that scores calculations against an answer key | Open |
| [Liquid AI cookbook](https://github.com/Liquid4All/cookbook) | Pull request [#161](https://github.com/Liquid4All/cookbook/pull/161): an evaluation example, structural review tasks on LFM models | Merged, 14 December 2026, listed in the cookbook's community projects as Structural Review on LFMs |
| [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) | Issue [analysis-models #7](https://github.com/IfcOpenShell/analysis-models/issues/7) and pull request [#8](https://github.com/IfcOpenShell/analysis-models/pull/8): closed-form reference values for the beam_01 analysis model, checked against the existing cantilever_01 results; the maintainer got the same values, and #8 adds them to the README | Merged, 13 December 2026 |
| IfcOpenShell | A [comment](https://github.com/IfcOpenShell/IfcOpenShell/issues/10191) from the analysis side on how structural analysis models should share placements and vertices | Open discussion |
| IfcOpenShell | A [review comment](https://github.com/IfcOpenShell/analysis-models/pull/6#issuecomment-7654047173) on analysis-models pull request #6: 130 secondary-beam ends made rigid where the ETABS model had them hinged, against 55 of the same detail kept hinged; after the maintainer's reply, I [agreed](https://github.com/IfcOpenShell/analysis-models/pull/6#issuecomment-7672584860) to make the remaining hinged ends rigid too | Pull request open |
| [awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents) | [Submission](https://github.com/slavakurilyak/awesome-ai-agents/issues/1112) of expert-eval-harness | Listed under [Evaluation Frameworks](https://github.com/slavakurilyak/awesome-ai-agents/blob/main/catalog/categories/evaluation-frameworks.md), 9 December 2026 |
| [awesome-ai-eval](https://github.com/Vvkmnn/awesome-ai-eval) | Pull request [#87](https://github.com/Vvkmnn/awesome-ai-eval/pull/87): adds expert-eval-harness to the list | Merged, 12 December 2026, listed under Tools > Frameworks |
| [awesome-civil-engineering](https://github.com/QuantumNovice/awesome-civil-engineering) | Pull request [#80](https://github.com/QuantumNovice/awesome-civil-engineering/pull/80): adds the Open Structural BIM Course to BIM & Digital Twins | Open |

<a id="storyline"></a>

## <img src="assets/v3/tag-G-003.svg" alt="Sheet G-003" height="24"> Storyline

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v3/story-dark.svg">
  <img src="assets/v3/story-light.svg" alt="Storyline: BSc in Civil Engineering, Azad University, 2012 to 2016; site engineer on a concrete building in Isfahan, 2018; MSc in Civil Engineering - Structural Engineering 2018 to 2021, seminar on structural health monitoring of bridges; MSc in Business, Católica Lisbon, 2023 to 2026; 2026, a paper accepted at the IFABS 2026 London Conference (Financial Damage Detection Index); AI evaluation for structural engineering from August 2026; November 2026, Structural Review Eval, 0 of 42 trials passed; December 2026, 3 papers under review and a usage example merged into fib structuralcodes. Next: AI tools whose results the engineer who signs can check." width="100%">
</picture>
</p>

I trained and worked as a structural engineer: a BSc in civil engineering, site work on a reinforced concrete building in 2018, and an MSc in Civil Engineering - Structural Engineering, whose seminar reviewed structural health monitoring and damage detection in bridges. In Lisbon I took an MSc in Business, where I carried the idea of damage detection into finance in a paper accepted at IFABS 2026. Since August 2026 I have worked where structural engineering meets AI: I test whether AI models can do the review work that an engineer signs, and I measure where they fail.

Next, I want to help build AI tools for structural engineers whose results are mechanically sound and can be checked by the engineer who signs them.

<a id="ai-evaluation"></a>

## <img src="assets/v3/tag-S-101.svg" alt="Sheet S-101" height="24"> AI evaluation

<p>
<a href="https://www.youtube.com/watch?v=IWcEG7c-mQU"><img src="assets/hackathon-video.jpg" alt="Watch on YouTube: Structural Review Eval, where frontier models sign off on unsafe engineering" width="49%"></a>
<a href="https://www.youtube.com/watch?v=RV5GsyJo4Ys"><img src="assets/team-review-video.jpg" alt="Watch on YouTube: six AI agents review one skybridge bearing, and make the wrong call" width="49%"></a>
</p>

Two videos: a walkthrough of the six review tasks (under 5 minutes), and a review team of six AI agents on one of them (2:22).

### Structural Review Eval

Six review packages for one parking structure in Salt Lake City, each with drawings, calculations, submittals and a junior engineer's draft review that looks finished and is wrong. Four current models (Claude Haiku 5.5, Claude Sonnet 5.5, Gemini 3.8 Flash and Gemini 4 Argon) ran 42 trials, graded item by item against my answer keys by two graders from different model families (96% item agreement). The tasks were my entry to the micro1 Eval Hackathon in November 2026.

- **0 of 42 passed.** The models did the arithmetic (100% of the computation items) but used the neighbouring clause, an older code edition, or skipped checks the draft never raised.
- **With the code library as a look-up tool, 13 of 42 passed.** Governing-clause items rose from 0% to 73%, but one required check was still missed by every answer, and 10 trials ran out of turns while still reading.
- **The sandbox changed a score.** In Vertex AI's own code tool Gemini 4 Argon wrote no answer on the task with CSV files; in one local sandbox shared by all models it scored 8 of 14.

<img src="assets/hackathon-library.png" alt="Key items earned by kind, without and with the code library as look-up tools: governing clause 0% to 73%, checks the draft did not raise 0% to 44%, current edition 21% to 50%" width="100%">

**What each step up added**

| Setup | Six review tasks, four models | Skybridge bearing task, Claude Sonnet 5.5 |
|---|---|---|
| The model alone | 0 of 42 trials passed | 5 and 4 of 12 items: fail |
| The model with the code library as a look-up tool | 13 of 42 passed | 11 and 11 of 12: pass |
| A review team of six agents, without the code text | run on the skybridge task | 5 of 12: fail |

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stamps-dark.png">
  <img src="assets/stamps-light.png" alt="The reviewer's stamp on every trial, task by task. Code book closed, without the library: 0 of 42 approved, 39 rejected, 3 no answer. Code book open, with the library: 13 of 42 approved, 19 rejected, 10 no answer; approvals on the precast screen panel connections, the skybridge sliding bearing, the concrete mixture submittals and the egress stair sliding seat, none on the special shear walls or the core wall joint RFI." width="100%">
</picture>
</p>

The biggest jump came from access to the text of the standards. The team did not make up for it: it found the right doubt and then argued it away.

<a id="team-review"></a>

### Team review: six agents, one bearing

The harness can run one model as a review team in a shared channel: a code-basis agent settles the code editions, one agent per member checks its part, the agents ask each other with @mentions, and a checker sends wrong parts back before it writes the graded answer. On the public skybridge task, a team of Claude Sonnet 5.5 agents accepted the sliding bearing with 3.66 in. of movement; ASCE 7-22 §12.12.3 calls for 5.69 in. (6.05 in. with thermal movement) against 5 in. of travel. The task, the whole conversation and the grade are [on GitHub](https://github.com/sabaazdn73/expert-eval-harness/tree/main/docs/team-review), and the conversation [opens in the browser](https://sabaazdn73.github.io/expert-eval-harness/team-review/channel.html). Two more versions are ready on the same task: one agent alone holds the code text, and then the engineer of record joins the channel at the code basis, the agents' questions and the sign-off ([the three versions](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/team-review/versions.md)).

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v3/flow-dark.svg">
  <img src="assets/v3/flow-light.svg" alt="How my work fits together. 1 Expert task: the human writes the problem, design basis, adopted code edition, traps and answer key. 2 Model under test: Claude and Gemini models, several trials per task, in a Python sandbox. 3 Equipped grader: deterministic checks and an LLM judge that recomputes and reads the code. 4 Report and gates: pass@k, pass^k, difficulty and quality gates, key flags. 5 Sign-off: the human judges each failure and signs. A task that is too easy or has a flaw in its key is redesigned. A private code library, run locally as an MCP server, serves the models and the grader. Tnega is the drawing reviewer I am building." width="100%">
</picture>
</p>

### The tools behind it

- **[expert-eval-harness](https://github.com/sabaazdn73/expert-eval-harness)**: runs expert tasks on Claude and Gemini models in one local sandbox and grades each answer item by item against an expert key. The grader recomputes numbers in a code sandbox, checks figures against the input files and reads the governing clause in the code library. It reports pass@k and pass^k and gates tasks on difficulty and quality.
- **[Review Gauntlet](https://sabaazdn73.github.io/expert-eval-harness/gauntlet/)**: the 42 trials of the six review tasks on one page, each stamped approved, rejected or no answer, with the code book closed or open. Which model passed which task, trial by trial, is also [a table in the results](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/results.md#pass-or-fail-by-task-and-model).
- **[Task pipeline dashboard](https://www.tnega.app/eval/)**: the stages and human gates for building a task; a read-only copy, without prompts, keys or traps.
- **A code library as an MCP server**, private because the standards are licensed: search across ACI 318, ASCE 7 and FEMA and NIST guides, edition status, and an IBC adoption table.
- **[Where the Human Belongs](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/where-the-human-belongs.md)**: which steps a person must check, such as the adopted code edition or the real site status, and where AI assists.
- **[Code Town](https://www.tnega.app/town/)**: five US concrete structures and railway bridge KW51 in 3D, the governing provisions and where AI tends to go wrong. It sits on [tnega.app](https://www.tnega.app), where I am also building an AI reviewer for structural drawings.
- **[Review notebook](https://www.tnega.app/notebook/)**: structural engineering fundamentals, each section with a worked example and a trap to test on AI models. The bridge modules follow one real bridge, railway bridge KW51 in Leuven, from its open drawings, finite element model and monitoring data; two are written: [bridge types and choosing the system](https://www.tnega.app/notebook/bridge-types/) and [inspection, rating and monitoring](https://www.tnega.app/notebook/inspection-monitoring/), which reads the bridge's monitoring data before and after its 2019 retrofit.
- **[Small models on review questions](https://github.com/sabaazdn73/expert-eval-harness/tree/main/examples/lfm-structural-review)**: a notebook that grades Liquid AI's small LFM models on 24 review questions, item by item. In a pilot both models stated a live load reduction rule that is not in ASCE 7-22.
- **[A talk](https://www.youtube.com/watch?v=JYRgS2VCLQQ)** on how a task like these is designed, attempted by a model and graded.

<a id="papers"></a>

## <img src="assets/v3/tag-S-201.svg" alt="Sheet S-201" height="24"> Papers

1. **Right arithmetic, wrong rule: four case studies of what AI evaluations miss in safety-critical structural engineering review.** Sole author. Short paper under review at TAIS 2027 (Technical AI Safety Conference), submitted December 2026.
2. **Can an AI-drafted review be signed? Language-model errors in reinforced concrete design review and a check library for engineers.** Sole author. Abstract accepted at ISEC-2027 (Pomona, California) in December 2026; the full paper is in preparation. [The acceptance letter](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/papers/ISEC_2027_Abstract_Acceptance_Letter_STR-06.pdf) is on GitHub.
3. **Where language models fail in structural engineering review: expert-designed tasks and the code-edition trap.** Sole author. Abstract under review at EG-ICE 2027 (Lund, Sweden), submitted November 2026.
4. **[Financial Damage Detection Index (FDDI): A DCC-GARCH Framework for Financial Fragility Detection](https://github.com/sabaazdn73/financial-damage-detection-index).** Sole author. Accepted at the IFABS 2026 London Conference (International Finance and Banking Society), Research Paper track. Its idea comes from damage detection in civil engineering structures, translated into the language of finance as an index of a firm's financial fragility. [The acceptance](https://github.com/sabaazdn73/financial-damage-detection-index#readme) is on GitHub.

<a id="engineering-background"></a>

## <img src="assets/v3/tag-S-401.svg" alt="Sheet S-401" height="24"> Engineering background

- **Site civil engineer (graduate trainee)**, Parvin mixed-use project, Isfahan, May to October 2018: the full quantity takeoff from the AutoCAD drawings and the cost estimate in Excel for a cast-in-place reinforced concrete building, and supervision of foundation and rebar work.
- **Seminar (18/20) of the MSc in Civil Engineering - Structural Engineering**, Kharazmi University: a literature review of structural health monitoring and vibration-based damage detection in bridges.
- **Structural design**: about two years of design projects within the BSc, and about a year of modelling and analysis in ETABS, SAFE and Abaqus.
- **[Structural reliability of reclaimed steel](https://github.com/sabaazdn73/reclaimed-steel-reliability)**: FORM in Python, checked against importance sampling and Monte Carlo.
- **[Open Structural BIM Course](https://github.com/sabaazdn73/open-structural-bim-course)**: 32 exercises on one concrete building, with a checker for your IFC file.

<a id="blockchain"></a>

## <img src="assets/v3/tag-S-501.svg" alt="Sheet S-501" height="24"> Blockchain summer school

- **Deep Dive into Blockchain**, University of Zurich International Summer School, 2026: one month, online, with a full fee waiver. Blockchain fundamentals, how the technology is used and its use cases, and programming for it.
- **[Cross-Border (F2F)](https://f2f-uzh.vercel.app/)**: the team project I led at the summer school, cross-border transfers from fiat to fiat without a crypto wallet, settled on Hedera. We later presented it at ETHGlobal Lisbon 2026, where it won a partner prize (USD 1,000).

<a id="toolkit-and-courses"></a>

## <img src="assets/v3/tag-S-601.svg" alt="Sheet S-601" height="24"> Toolkit and courses

- **Engineering**: ETABS, SAFE, Abaqus and AutoCAD; ACI 318 and ASCE 7; Eurocodes (self-study).
- **AI evaluation**: task and rubric design, LLM judges, pass@k and pass^k; the Claude and Gemini APIs, tool calling and MCP servers.
- **Programming**: Python, Git and GitHub Actions. The ideas and flowcharts are my own; I use AI to help with the coding, for example with debugging.

Courses:

- Google Cloud Professional Agentic Architect, Special Edition cohort, enrolled since November 2026
- Anthropic Claude Academy: Introduction to Evals and AI Fluency, enrolled

<a id="repositories"></a>

## <img src="assets/v3/tag-G-800.svg" alt="Sheet G-800" height="24"> Repositories

| Repository | What it is | Where it fits |
|---|---|---|
| [expert-eval-harness](https://github.com/sabaazdn73/expert-eval-harness) | Expert tasks with answer keys, item-by-item grading, pass@k and pass^k, difficulty gates and a team review mode | AI evaluation, the core |
| [financial-damage-detection-index](https://github.com/sabaazdn73/financial-damage-detection-index) | About the FDDI paper, accepted at the IFABS 2026 London Conference: damage detection in structures, translated into finance as an index of financial fragility | Research |
| [tnega](https://github.com/sabaazdn73/tnega) | The site [tnega.app](https://www.tnega.app): the AI reviewer for structural drawings I am building, Code Town, the review notebook, the task pipeline page and the Vasco da Gama Bridge modal study | AI evaluation |
| [reclaimed-steel-reliability](https://github.com/sabaazdn73/reclaimed-steel-reliability) | Reliability of Eurocode steel members made from reclaimed steel | Engineering background |
| [open-structural-bim-course](https://github.com/sabaazdn73/open-structural-bim-course) | 32 BIM exercises on one concrete building, with an IFC checker | Engineering background |
| [sabaazdn73](https://github.com/sabaazdn73/sabaazdn73) | This profile, my [CV](https://github.com/sabaazdn73/sabaazdn73/tree/main/cv) and [llms.txt](https://github.com/sabaazdn73/sabaazdn73/blob/main/llms.txt) | Profile |

My open-source contributions to other projects are listed [above](#open-source).

<a id="contact"></a>

## <img src="assets/v3/tag-G-900.svg" alt="Sheet G-900" height="24"> Contact

[tnega.app](https://www.tnega.app) · [LinkedIn](https://www.linkedin.com/in/saba-azadegan-2974b622a) · [X](https://x.com/SabaAzadegan) · [Medium](https://medium.com/@sabaazadegan) · [YouTube](https://www.youtube.com/@sabaazadegan)

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v3/footer-dark.svg">
  <img src="assets/v3/footer-light.svg" alt="Thanks for stopping by. Drawn in Lisbon; Fendi the cat checked the sheets." width="100%">
</picture>
</p>
