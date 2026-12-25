# Saba Azadegan

Independent researcher and developer · AI evaluation for structural engineering

Lisbon, Portugal · <sabaazad93@gmail.com>

[linkedin.com/in/saba-azadegan-2974b622a](https://www.linkedin.com/in/saba-azadegan-2974b622a/) · [github.com/sabaazdn73](https://github.com/sabaazdn73) · [tnega.app](https://www.tnega.app/) · [medium.com/@sabaazadegan](https://medium.com/@sabaazadegan) · [youtube.com/@sabaazadegan](https://www.youtube.com/@sabaazadegan) · [orcid.org/0009-0004-9006-4469](https://orcid.org/0009-0004-9006-4469) · [researchgate.net/profile/Saba-Azadegan](https://www.researchgate.net/profile/Saba-Azadegan)

**Visual CV: [claude.ai/artifact/JLwnJnxrruLnH2ggXPExnt](https://claude.ai/artifact/JLwnJnxrruLnH2ggXPExnt)**

## Profile

- Independent researcher and developer with an MSc in Civil Engineering - Structural Engineering (Kharazmi University) and an MSc in Business (Católica Lisbon). My main work is AI evaluation for structural engineering: I write expert review tasks from realistic project documents, measure how often AI models get the code checks right and report where they fail. Behind this are the seminar of that MSc, a review of structural health monitoring and damage detection in bridges, and site work on a reinforced concrete building.
- **Results:** on six of my review tasks in the micro1 Eval Hackathon (Nov 2026), four current models passed 0 of 42 trials, and 13 of 42 with the cited standards available to look up. On the review tasks I designed for DataAnnotation, 58 of 60 final model runs failed.
- **Next:** AI tools for structural engineers whose results are mechanically sound and can be checked by the engineer who signs them.

## Education

### MSc in Business

*Católica Lisbon School of Business and Economics, Portugal · 2023 to 2026 · Final average 14/20 · Taught in English*

- Thesis (17/20): “Digital Identity + Verification Graph”.

### MSc in Civil Engineering - Structural Engineering

*Kharazmi University, Iran · 2018 to 2021 · GPA 15.75/20 (programme average 14.95/20)*

- Finite Element Methods (18/20), Theory of Elasticity (18.25/20), Advanced Reinforced Concrete Structures (17.5/20); structural dynamics and seismology.
- Seminar (18/20): a literature review of structural health monitoring and vibration-based damage detection in bridges. Coursework track: the seminar and two additional specialised courses complete the degree.

### BSc in Civil Engineering

*Azad University, West Tehran Branch, Iran · 2012 to 2016 · GPA 15.84/20*

- About two years of structural design projects within the degree.

### Deep Dive into Blockchain, International Summer School

*University of Zurich, Switzerland · 2026 · One month, online · Industry Scholarship (full fee waiver, CHF 1,000)*

- Blockchain fundamentals, use cases and programming. I led my team’s project, Cross-Border (F2F) ([f2f-uzh.vercel.app](https://f2f-uzh.vercel.app/)), fiat-to-fiat transfers across borders settled on Hedera, which we later presented at ETHGlobal Lisbon 2026.

## Experience

### Freelance Researcher, AI Evaluation for Structural Engineering

*Remote, freelance · Aug 2026 to present*

- I write expert review tasks from realistic reinforced concrete project documents and test Claude and Gemini models on them with my own open-source harness (see Projects), because AI models are being tried for structural review without a clear measure of how often they get code checks right.
- Open-source contributions on GitHub:
    - **fib structuralcodes** (Eurocodes and fib Model Code in Python): a usage example (merged); review comments on the ACI 318 pull requests.
    - **pyOMA2** (operational modal analysis): two fixes with tests, and documentation (merged).
    - **IfcOpenShell** (BIM and IFC library): closed-form reference values for a structural analysis model (merged), and review comments.
    - **Eclipse SUMO** (traffic simulation): a fix for road closures by vehicle class (merged); **OpenSees**, **PyCBA**, **PyBTLS**: pull requests open.
    - **Liquid AI cookbook:** an evaluation example (merged); **OpenEnv:** a structural review environment (pull request open).


### AI Trainer, Civil and Structural Engineering

*DataAnnotation (Surge AI) · Remote, freelance · Oct 2026 to Nov 2026*

- AI agents misapply design rules in ways that simple tests miss. I spent more than 240 hours designing 20 realistic review tasks on US reinforced concrete (ACI 318, ASCE 7), each with an answer key checked against the code text and a written reason why each AI answer was right or wrong.

### Generalist Expert

*Mercor · Remote, freelance · Aug 2026*

- I rated AI answers to business tasks for accuracy, reasoning, instruction-following and usefulness, with a written reason for every rating, because such answers can sound right and still be wrong.

### Site Civil Engineer (graduate trainee), Parvin mixed-use project

*Aghigh Naghsh-e-Jahan Investment Holding · Isfahan, Iran · May 2018 to Oct 2018*

- I did the full quantity takeoff from the AutoCAD drawings and the cost estimate in Excel for a cast-in-place reinforced concrete building, so the project had reliable quantities and costs; I supervised foundation and rebar work, and supported the project manager with planning.

## Projects

**Expert eval harness** *· 2026 · [github.com/sabaazdn73/expert-eval-harness](https://github.com/sabaazdn73/expert-eval-harness) · Python, Claude and Gemini APIs, GitHub Actions*

- Runs each task several times per model and scores every answer item by item against the expert key, with pass@k, pass^k, confidence intervals and difficulty and quality gates, because a single answer says little about how reliably a model handles expert work.
- Two LLM judges from different model families agreed on 96% of items; every disagreement goes to a human expert. A team review mode runs one model as a review team in a shared channel ([video](https://www.youtube.com/watch?v=RV5GsyJo4Ys)).
- A notebook scores any OpenAI-compatible model on 24 structural review tasks; in a pilot on six of them, Liquid AI's LFM2.5-24B-A2B earned 10 of 16 items and LFM3-1.7B 4 of 16, and both stated a live load reduction rule that is not in ASCE 7-22.

**Task pipeline and method** *· 2026 · [tnega.app/eval](https://www.tnega.app/eval/) · [video walkthrough](https://www.youtube.com/watch?v=IWcEG7c-mQU) · JavaScript*

- AI serves as an assistant in my method; the engineer owns the facts that change, such as the code edition a jurisdiction has adopted. My article [“Where the Human Belongs”](https://medium.com/@sabaazadegan/where-the-human-belongs-ab775c2fa3f7) sets out which steps the engineer must check; the pipeline page shows each hackathon task’s nine stages and results.

**Code Town** *· 2026 · [tnega.app/town](https://www.tnega.app/town/) · three.js*

- Reviewers need to see where in a building an AI model tends to go wrong. Code Town shows seven structures in 3D at true scale: five US concrete structures, with geometry from FEMA, FHWA and code sources, railway bridge KW51 from KU Leuven's model, and a concrete girder road bridge; clicking a part shows the governing provisions and the errors AI models tend to make there (88 failure cards, 25 review scenarios).

**Review notebook** *· 2026 · [tnega.app/notebook](https://www.tnega.app/notebook/) · Python*

- An evaluator has to know structural fundamentals to judge a model’s reasoning. Each section gives the idea, a worked example, a practice problem and a trap to test on AI models, with every number computed in a script; five modules: 99 sections, 99 figures, 40 harness tasks.
- Bridge module B11 reads 15 months of monitoring data from railway bridge KW51 (KU Leuven): I took the temperature effect out of the hourly natural frequencies, and daily Hotelling T² and MEWMA control charts flagged the first day of the 2019 retrofit ([page](https://www.tnega.app/notebook/inspection-monitoring/)).

**Open road safety data for Belgium, the Netherlands and Germany** *· 2026 · [doi.org/10.5281/zenodo.25568485](https://doi.org/10.5281/zenodo.25568485) · [map](https://sabaazdn73.github.io/open-road-safety-data-be-nl-de/) · Python*

- Road safety studies in these countries start from open sources that differ in format, terms and quality. I put open records of bridges, road works, crashes, traffic counts, speed limits and road links from 62 sources into tables with the same fields in each country, joined per bridge, per road and per region, and published them with a map, an MCP server and a plugin for AI assistants (listed in the plugin directory of Claude), the terms of every source and 233 checks of the files.

## Papers

**Can an AI-drafted review be signed? Language-model errors in reinforced concrete design review and a check library for engineers** *· Sole author · abstract accepted, ISEC-2027 (Pomona, California) · Dec 2026*

Model errors on six review tasks classified by what they would mean in a signed review (life safety, durability or cost), with a checklist for the engineer of record and Code Town as an open check library. Even with the standards available, 15 of 25 answered trials on tasks with life-safety items missed at least one of them.

**Where language models fail in structural engineering review: expert-designed tasks and the code-edition trap** *· Sole author · abstract under review, EG-ICE 2027 (Lund, Sweden) · submitted Nov 2026*

The same tasks, seen from the evaluation method: the failures came from the governing rule or code edition, not from arithmetic.

**Right arithmetic, wrong rule: four case studies of what AI evaluations miss in safety-critical structural engineering review** *· Sole author · short paper under review, TAIS 2027 (Technical AI Safety Conference) · submitted Dec 2026*

The same kind of review work in four evaluation settings: expert tasks for an AI-training platform, held-out review tasks on four commercial models, a six-agent review team that raised the correct doubt and then argued it away, and a commercial engineering app builder whose app understated a bending moment by a factor of 1,000 while its own validation step reported it as working. The models did the computation well and failed at choosing the governing rule and code edition, and at checking whether a value is true.

**Financial Damage Detection Index (FDDI): A DCC-GARCH Framework for Financial Fragility Detection** *· Sole author · accepted, IFABS 2026 London Conference, Research Paper track · [on GitHub](https://github.com/sabaazdn73/financial-damage-detection-index)*

I translated damage detection in civil engineering structures into the language of finance, as an index of a firm's financial fragility (review score 7.4/10).

## Awards and programmes

- Partner prize (USD 1,000), ETHGlobal Lisbon 2026, for Cross-Border (F2F).
- IFABS Grant for Young Researchers (GBP 450 fee waiver), IFABS 2026 London Conference.
- Google Cloud Professional Agentic Architect, Special Edition cohort (enrolled since Nov 2026); Anthropic Claude Academy: Introduction to Evals and AI Fluency (enrolled); Mercor: Introduction to Agents.

## Skills

- **AI evaluation:** task and rubric design, LLM judges, pass@k and pass^k; Claude and Gemini APIs, tool calling and MCP servers.
- **Programming:** Python (NumPy, pandas, scikit-learn), Git and GitHub Actions. The ideas and flowcharts are my own; I use AI to help with the coding, for example with debugging.
- **Engineering:** ETABS, SAFE and Abaqus (about a year of modelling and analysis), AutoCAD; ACI 318, ASCE 7 and Eurocodes (self-study).
- **Languages:** English (professional), Persian (native). **Photography:** since 2017, mainly architectural ([portfolio](https://www.tnega.app/photography/)).
