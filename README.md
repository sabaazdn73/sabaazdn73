### Hi, I'm Saba Azadegan 👋

Independent researcher and developer in Lisbon. I test how AI models review structural engineering work, and measure where they go wrong.

<a href="https://www.tnega.app/town/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/code-town-dark.webp">
    <img src="assets/code-town-light.webp" alt="Code Town as tnega.app draws it, seven structures at true scale with their name tags: a commercial and office building, a residential tower, a public parking structure, foundations and retaining walls, railway bridge KW51, a mixed-use podium building and a concrete girder road bridge. The colors change from member type to AI error risk and back." width="100%">
  </picture>
</a>

<sub>Code Town: my 3D town of structures taken from FEMA, FHWA and KU Leuven sources, with the governing provisions and where AI tends to go wrong. The colors change from member type to AI error risk, as on the site. <a href="https://www.tnega.app/town/">Open it in 3D</a>.</sub>

### ⚡ Engineering

![ETABS](https://img.shields.io/badge/ETABS-1F4E79?style=for-the-badge)
![SAFE](https://img.shields.io/badge/SAFE-1F4E79?style=for-the-badge)
![Abaqus](https://img.shields.io/badge/Abaqus-1F4E79?style=for-the-badge)
![AutoCAD](https://img.shields.io/badge/AutoCAD-1F4E79?style=for-the-badge)
![FreeCAD](https://img.shields.io/badge/FreeCAD-1F4E79?style=for-the-badge&logo=freecad&logoColor=white)
![IfcOpenShell](https://img.shields.io/badge/IfcOpenShell-1F4E79?style=for-the-badge)
![ACI 318](https://img.shields.io/badge/ACI%20318-7A4E2D?style=for-the-badge)
![ASCE 7](https://img.shields.io/badge/ASCE%207-7A4E2D?style=for-the-badge)
![Eurocodes](https://img.shields.io/badge/Eurocodes-7A4E2D?style=for-the-badge)

### ⚡ AI evaluation and code

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-0C55A5?style=for-the-badge&logo=scipy&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini%20API-1A73E8?style=for-the-badge&logo=googlegemini&logoColor=white)
![MCP servers](https://img.shields.io/badge/MCP%20servers-0F766E?style=for-the-badge)
![LLM judges](https://img.shields.io/badge/LLM%20judges-0F766E?style=for-the-badge)
![pass@k](https://img.shields.io/badge/pass%40k-0F766E?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

<sub>The ideas and flowcharts are my own; I use AI to help with the coding, for example with debugging.</sub>

### 📊 Results

| 0 of 42 | 13 of 42 | 58 of 60 |
|:---:|:---:|:---:|
| review trials passed by four current models | passed once the cited standards could be looked up | final model runs failed the review tasks I designed for AI training |

### 🔧 Open source

- **[fib StructuralCodes](https://github.com/fib-international/structuralcodes)**: usage example [#396](https://github.com/fib-international/structuralcodes/pull/396) merged, now working on [#336](https://github.com/fib-international/structuralcodes/issues/336)
- **[pyOMA2](https://github.com/dagghe/pyOMA2)**: fixes [#60](https://github.com/dagghe/pyOMA2/pull/60) and [#63](https://github.com/dagghe/pyOMA2/pull/63) and documentation [#61](https://github.com/dagghe/pyOMA2/pull/61) merged
- **[Eclipse SUMO](https://github.com/eclipse-sumo/sumo)** (traffic simulation): fix for road closures that apply to some vehicle classes, [#20913](https://github.com/eclipse-sumo/sumo/pull/20913) merged
- **[IfcOpenShell](https://github.com/IfcOpenShell/analysis-models)**: reference values for an analysis model, [#8](https://github.com/IfcOpenShell/analysis-models/pull/8) merged
- **[Liquid AI cookbook](https://github.com/Liquid4All/cookbook)**: evaluation example [#161](https://github.com/Liquid4All/cookbook/pull/161) merged
- **[OpenEnv](https://github.com/openenv/OpenEnv)**: structural review environment [#1808](https://github.com/openenv/OpenEnv/pull/1808) open
- **Also open**: point and partial loads on Timoshenko beams in [OpenSees #1893](https://github.com/OpenSees/OpenSees/pull/1893), result panels in [PyCBA #196](https://github.com/ccaprani/pycba/pull/196), a clearer parameter name in [PyBTLS #157](https://github.com/ccaprani/btls/pull/157)
- **Listed in** [awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents/blob/main/catalog/categories/evaluation-frameworks.md) and [awesome-ai-eval](https://github.com/Vvkmnn/awesome-ai-eval) (expert-eval-harness), [awesome-civil-engineering](https://github.com/QuantumNovice/awesome-civil-engineering) (BIM course)

### 📁 Projects

- **[expert-eval-harness](https://github.com/sabaazdn73/expert-eval-harness)**: expert review tasks, item-by-item grading against an answer key, pass@k and pass^k ([results](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/results.md), [video](https://www.youtube.com/watch?v=IWcEG7c-mQU))
- **[tnega.app](https://www.tnega.app)**: Code Town, a [review notebook](https://www.tnega.app/notebook/) and the AI reviewer for structural drawings I am building
- **[open-structural-bim-course](https://github.com/sabaazdn73/open-structural-bim-course)**: 32 BIM exercises on one concrete building, with an IFC checker
- **[reclaimed-steel-reliability](https://github.com/sabaazdn73/reclaimed-steel-reliability)**: FORM in Python for steel members made from reclaimed steel
- **[open-road-safety-data-be-nl-de](https://github.com/sabaazdn73/open-road-safety-data-be-nl-de)**: open records of bridges, road works, crashes, traffic counts, speed limits and road links for Belgium, the Netherlands and Germany from 62 sources, in tables with the same fields in each country. Listed in the plugin directory of Claude as Open Road Safety Data: BE, NL, DE ([plugin and guide for other assistants](https://github.com/sabaazdn73/open-road-safety-data-be-nl-de#with-your-own-assistant-or-agent), [map](https://sabaazdn73.github.io/open-road-safety-data-be-nl-de/), [MCP server](https://github.com/sabaazdn73/open-road-safety-data-be-nl-de/tree/main/mcp) for looking it up with an assistant, [DOI 10.5281/zenodo.25568485](https://doi.org/10.5281/zenodo.25568485))
- **[Cross-Border (F2F)](https://f2f-uzh.vercel.app/)**: fiat-to-fiat transfers settled on Hedera, partner prize at ETHGlobal Lisbon 2026

### 📄 Papers

- **TAIS 2027**: Right arithmetic, wrong rule (under review)
- **ISEC-2027**: Can an AI-drafted review be signed? ([abstract accepted](https://github.com/sabaazdn73/expert-eval-harness/blob/main/docs/papers/ISEC_2027_Abstract_Acceptance_Letter_STR-06.pdf))
  <details><summary>Read the abstract</summary>

  **Can an AI-drafted review be signed? Language-model errors in reinforced concrete design review and a check library for engineers**<br>
  Saba Azadegan. ISEC-2027, Structures track, reinforced concrete structures (Ref. STR-06)

  Engineers of record are starting to receive reviews of submittals, RFIs and delegated designs drafted with AI. This paper looks at that work from the reviewing engineer's side: which errors such drafts make, what each would mean for the structure, and what the engineer has to check before signing. We use six review tasks written by a structural engineer on fictional reinforced concrete projects designed to the 2024 IBC as adopted by Utah, ASCE 7-22 and ACI 318-19. Four current language models answered each task in the same environment, 42 trials in all, scored against the engineer's written key. The arithmetic was almost always right, yet no trial produced a review an engineer could sign: the models applied an older code edition, checked a neighbouring clause instead of the governing one, or accepted items the draft never questioned. With the cited standards available for look-up, 13 of 42 trials passed. We classify the errors by their consequence for the structure, from cost to life safety, and propose a short checklist for the engineer of record. As a second contribution, we present an open check library for reinforced concrete review: an interactive 3D model of six structure types at true scale, in which each member group links to its governing provisions, the checks that matter and the failures a general AI model is likely to make, with 84 failure cards and 25 review scenarios built from public codes and federal design examples.

  </details>
- **EG-ICE 2027**: Where language models fail in structural engineering review (abstract under review)
- **IFABS 2026**: Financial Damage Detection Index, structural damage detection carried over to company finance (accepted at the IFABS 2026 London Conference, [full paper](https://github.com/sabaazdn73/financial-damage-detection-index/tree/main/paper))

### 🎓 Education

MSc in Civil Engineering - Structural Engineering, Kharazmi University (2021)<br>
MSc in Business, Católica Lisbon (2026)<br>
BSc in Civil Engineering, Azad University (2016)

### 🌎 Find me

[tnega.app](https://www.tnega.app) | [LinkedIn](https://www.linkedin.com/in/saba-azadegan-2974b622a) | [X](https://x.com/SabaAzadegan) | [Medium](https://medium.com/@sabaazadegan) | [YouTube](https://www.youtube.com/@sabaazadegan) | [ORCID](https://orcid.org/0009-0004-9006-4469) | [ResearchGate](https://www.researchgate.net/profile/Saba-Azadegan) | [CV](https://github.com/sabaazdn73/sabaazdn73/tree/main/cv) | [llms.txt](https://github.com/sabaazdn73/sabaazdn73/blob/main/llms.txt)
