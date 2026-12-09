# Saba Azadegan

Independent researcher and developer · AI evaluation for structural engineering

Lisbon, Portugal · <sabaazad93@gmail.com>

[linkedin.com/in/saba-azadegan-2974b622a](https://www.linkedin.com/in/saba-azadegan-2974b622a/) · [github.com/sabaazdn73](https://github.com/sabaazdn73) · [tnega.app](https://www.tnega.app/) · [medium.com/@sabaazadegan](https://medium.com/@sabaazadegan) · [youtube.com/@sabaazadegan](https://www.youtube.com/@sabaazadegan)

**Visual CV: [claude.ai/artifact/JLwnJnxrruLnH2ggXPExnt](https://claude.ai/artifact/JLwnJnxrruLnH2ggXPExnt)**

## Summary

- Independent researcher and developer with an MSc in Structural Engineering (Kharazmi University) and an MSc in Business (Católica Lisbon). My main work is AI evaluation for structural engineering: I write expert review tasks from realistic project documents, measure how often AI models get the code checks right and report where they fail. Behind this are 18 months of graduate research on damage detection in bridges and site work on a reinforced concrete building.
- **Results:** on six of my review tasks in the micro1 Eval Hackathon (Nov 2026), four current models passed 0 of 42 trials, and 13 of 42 with the cited standards available to look up. On the review tasks I designed for DataAnnotation, 58 of 60 final model runs failed.
- **Next:** AI tools for structural engineers whose results are mechanically sound and can be checked by the engineer who signs them.

## AI evaluation: experience

### Freelance Researcher, AI Evaluation for Structural Engineering

*Remote, freelance · Aug 2026 to present*

- I write expert review tasks from realistic reinforced concrete project documents and test Claude and Gemini models on them with my own open-source harness (below), because AI models are being tried for structural review without a clear measure of how often they get code checks right.

### AI Trainer, Civil and Structural Engineering

*DataAnnotation (Surge AI) · Remote, freelance · Oct 2026 to Nov 2026*

- AI agents misapply design rules in ways that simple tests miss. I spent more than 240 hours designing 20 realistic review tasks on US reinforced concrete (ACI 318, ASCE 7), each with an answer key checked against the code text and a written reason why each AI answer was right or wrong.

### Generalist Expert, Global Business

*Mercor · Remote, freelance · Aug 2026*

- I rated AI answers to business tasks for accuracy, reasoning, instruction-following and usefulness, with a written reason for every rating, because such answers can sound right and still be wrong.

## AI evaluation: projects

**Expert eval harness** *· 2026 · [github.com/sabaazdn73/expert-eval-harness](https://github.com/sabaazdn73/expert-eval-harness) · Python, Claude and Gemini APIs, GitHub Actions*

- Runs each task several times per model and scores every answer item by item against the expert key, with pass@k, pass^k, confidence intervals and difficulty and quality gates, because a single answer says little about how reliably a model handles expert work.
- On the hackathon tasks two LLM judges from different model families agreed on 96% of items; every disagreement goes to a human expert.
- A team review mode runs one model as a review team in a shared channel, with a checker that sends wrong parts back ([video](https://www.youtube.com/watch?v=RV5GsyJo4Ys)).

**Structural review on Liquid AI’s small models** *· Dec 2026 · example in the harness · Python notebook, llama-server*

- Small models that run on a laptop are starting to be used for engineering questions. A notebook scores any OpenAI-compatible model on 24 structural review tasks, item by item against the key.
- In a pilot on six tasks, LFM2.5-24B-A2B earned 10 of 16 items and LFM3-1.7B 4 of 16: both stated a live load reduction rule that is not in ASCE 7-22, and one gave the right uplift at a support for the wrong reason, which only reading the answer shows.

**Task pipeline and method** *· 2026 · [tnega.app/eval](https://www.tnega.app/eval/) · [video walkthrough](https://www.youtube.com/watch?v=IWcEG7c-mQU) · JavaScript*

- AI drafts task prompts and keys well but misses facts that change, such as the code edition a jurisdiction has adopted. My article [“Where the Human Belongs”](https://medium.com/@sabaazadegan/where-the-human-belongs-ab775c2fa3f7) sets out which steps the engineer must check; the pipeline page shows each hackathon task’s nine stages and results.

**RC Code Town** *· 2026 · [tnega.app/town](https://www.tnega.app/town/) · three.js*

- Reviewers need to see where in a building an AI model tends to go wrong. RC Code Town shows six types of US concrete structures in 3D at true scale, with geometry from FEMA, FHWA and code sources; clicking a part shows the governing provisions and the errors AI models tend to make there (84 failure cards, 25 review scenarios).

**Review notebook** *· 2026 · [tnega.app/notebook](https://www.tnega.app/notebook/) · Python*

- An evaluator has to know structural fundamentals to judge a model’s reasoning. Each section gives the idea, a worked example, a practice problem and a trap to test on AI models, with every number computed in a script; three modules: 82 sections, 85 figures, 24 harness tasks.

## Papers

**Right arithmetic, wrong rule: four case studies of what AI evaluations miss in safety-critical structural engineering review** *· Sole author · short paper under review, TAIS 2027 (Technical AI Safety Conference) · submitted Dec 2026*

The same kind of review work in four evaluation settings: expert tasks for an AI-training platform, held-out review tasks on four commercial models, a six-agent review team that raised the correct doubt and then argued it away, and a commercial engineering app builder whose app understated a bending moment by a factor of 1,000 while its own validation step reported it as working. The models did the computation well and failed at choosing the governing rule and code edition, and at checking whether a value is true; the paper gives eight practices in which the engineer who signs the review stays the final check.

**Can an AI-drafted review be signed? Language model errors in concrete design review** *· Sole author · abstract under review, ISEC-2027 (Pomona, California) · submitted Nov 2026*

A design review is only useful if an engineer can sign it. On six review tasks on fictional reinforced concrete projects (a submittal, a request for information or a delegated design), the study classifies model errors by what they would mean in a signed review (life safety, durability or cost) and gives a checklist for the engineer of record. Even with the standards available, 15 of 25 answered trials on tasks with life-safety items missed at least one of them.

**Where language models fail in structural engineering review: expert-designed tasks and the code-edition trap** *· Sole author · abstract under review, EG-ICE 2027 (Lund, Sweden) · submitted Nov 2026*

The same tasks, seen from the evaluation method: the failures came from the governing rule or code edition, not from arithmetic.

**Financial Damage Detection Index (FDDI): A DCC-GARCH Framework for Financial Fragility Detection** *· Sole author · accepted, IFABS 2026 London Conference, Research Paper track · [on GitHub](https://github.com/sabaazdn73/financial-damage-detection-index)*

I translated damage detection in civil engineering structures into the language of finance, as an index of a firm's financial fragility (review score 7.4/10).

## Open source

- **fib structuralcodes:** a usage example for the limit axial load at a given eccentricity, merged (Dec 2026), and review comments on the ACI 318 pull requests. **pyOMA2** (operational modal analysis): two fixes with tests and the documentation of the mode selection (open).
- **OpenEnv:** a structural review environment; **Liquid AI cookbook:** an evaluation example (both open). My expert-eval-harness is listed in awesome-ai-agents.

## Engineering experience

### Graduate Researcher, Damage Detection in Bridges

*Kharazmi University, Iran · About 18 months within the MSc*

- I modelled damage in bridges in Abaqus as local stiffness loss and studied how it shifts their natural frequencies and mode shapes, the basis of vibration-based structural health monitoring: damage changes a structure’s stiffness before it can be seen.

### Site Civil Engineer (graduate trainee), Parvin mixed-use project

*Aghigh Naghsh-e-Jahan Investment Holding · Isfahan, Iran · May 2018 to Oct 2018*

- I did the full quantity takeoff from the AutoCAD drawings and the cost estimate in Excel for a cast-in-place reinforced concrete building, so the project had reliable quantities and costs; I supervised foundation and rebar work, and supported the project manager with planning.

## Education

### MSc in Business

*Católica Lisbon School of Business and Economics, Portugal · 2023 to 2026 · Final average 14/20 · Taught in English*

- Thesis (17/20): “Digital Identity + Verification Graph”.

### MSc in Civil Engineering, Structural Engineering

*Kharazmi University, Iran · 2018 to 2021 · GPA 15.75/20 (programme average 14.95/20)*

- Finite Element Methods (18/20), Theory of Elasticity (18.25/20), Advanced Reinforced Concrete Structures (17.5/20); structural dynamics and seismology; seminar (18/20) reviewing structural health monitoring methods.

### BSc in Civil Engineering

*Azad University, West Tehran Branch, Iran · 2012 to 2016 · GPA 15.84/20*

- About two years of structural design projects within the degree.

### Deep Dive into Blockchain, International Summer School

*University of Zurich, Switzerland · 2026 · One month, online · Industry Scholarship (full fee waiver, CHF 1,000)*

- Blockchain fundamentals, how the technology is used and its use cases, and programming for it. I led my team’s project, Cross-Border (F2F) ([f2f-uzh.vercel.app](https://f2f-uzh.vercel.app/)), fiat-to-fiat transfers across borders settled on Hedera, which we later presented at ETHGlobal Lisbon 2026.

## Awards and programmes

- Partner prize (USD 1,000), ETHGlobal Lisbon 2026, for Cross-Border (F2F).
- IFABS Grant for Young Researchers (GBP 450 fee waiver), IFABS 2026 London Conference.
- Google Cloud Professional Agentic Architect, Special Edition cohort (enrolled since Nov 2026); Anthropic Claude Academy: Introduction to Evals and AI Fluency (enrolled); Mercor: Introduction to Agents.

## Skills

- **AI evaluation:** task and rubric design, LLM judges, pass@k and pass^k; Claude and Gemini APIs, tool calling and MCP servers.
- **Programming:** Python (NumPy, pandas, scikit-learn), Git and GitHub Actions. The ideas and flowcharts are my own; I use AI to help with the coding, for example with debugging.
- **Engineering:** ETABS, SAFE and Abaqus (about a year of modelling and analysis), AutoCAD; ACI 318, ASCE 7 and Eurocodes (self-study).
- **Languages:** English (professional), Persian (native). **Photography:** since 2017, mainly architectural ([portfolio](https://www.tnega.app/photography/)).
