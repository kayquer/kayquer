<img src="./assets/readme/hero.gif" width="100%" alt="Kayque Rotondo: Code, AI, Leadership and 3D. Low poly scenes in turn: a desk with code on the monitor, a neural network next to a reviewed page, a team climbing a hill toward a flag, and a 3D tree with an axis gizmo">

<p align="center">🇺🇸 English · <b>🇧🇷 <a href="README.pt-BR.md">Leia em português</a></b></p>

## About

I've been writing code since 2002, when I was 11, and I've worked with it since 2013. I've been the **IT Manager** at ImobiBrasil since 2018. There I run the real estate CRM end to end: the PHP, TypeScript and MySQL backend, the Flutter app and the infrastructure with CI/CD.

Outside work, I write Claude Code skills that review Portuguese text and check ABNT citations (the Brazilian academic citation standard). I also make educational games about the conscious use of natural resources and about Brazilian culture. The first one, [Guardião da Água](https://github.com/kayquer/guardiao_da_agua_js) (Water Guardian), is about water resources. I built it for my wife Claudia's professional master's degree in Geography at Unesp.

In my spare time I do 3D modeling and release everything into the public domain (CC0). There are 13 low poly packs so far, with Brazilian town buildings, endangered animals, rally cars and landmarks. The full list is [further down](#-low-poly-3d-assets).

## Projects

### 📐 [Português Técnico Controlado](https://github.com/kayquer/portugues-tecnico-controlado)

Rewrites technical text in Brazilian Portuguese so it can only be read one way. Inspired by ASD-STE100, with 9 rules of its own, 3 strictness levels and a bilingual EN/PT mode that checks whether both versions say the same thing.

<a href="https://github.com/kayquer/portugues-tecnico-controlado"><img src="./assets/readme/ptc.svg" width="100%" alt="Violation table for a runbook: PTC-1 'deve-se verificar' becomes 'verifique', PTC-4 'Realize a validação' becomes 'Valide', PTC-7 '1.5 GB' becomes '1,5 GB', PTC-8 'micro-serviços' becomes 'microsserviços'. Measured: 12.3 down to 7.5 words per sentence"></a>

Made for tutorials, documentation, runbooks and procedures. → [Install page](https://kayquer.github.io/portugues-tecnico-controlado/) (Claude Code, Claude.ai, Cursor, Codex, Gemini CLI, ChatGPT and Perplexity)

### 📚 [Citações ABNT](https://github.com/kayquer/citacoes-abnt-skill)

Checks whether the references in a thesis, paper or dissertation actually exist and applies the current ABNT standard with the rules of the university's own manual. Each work is looked up in five open databases (Crossref, OpenAlex, Semantic Scholar, Open Library and Google Books). A work only passes as verified if it shows up in at least two of them. References made up by AI, real titles with the wrong author and DOIs that belong to another work are reported separately.

<a href="https://github.com/kayquer/citacoes-abnt-skill"><img src="./assets/readme/citacoes-abnt.svg" width="100%" alt="Checker output: Deep learning and Pedagogia do oprimido verified in two databases; Attention is all you need attributed to Souza and Pereira flagged as a chimera; a paper on quantum neural networks in the coffee harvest not found in any database; below, (SILVA, 2020, s.p.) corrected to (Silva, 2020) under NBR 10520:2023"></a>

Formats according to NBR 6023:2025, 10520:2023 and 14724:2024. Ships profiles for 50 institutions, including USP, Unicamp, UFMG, UFRJ, the federal institutes and Fatec, each with a link to the official manual it was based on. It also generates the institution's Word template and exports the bibliography as BibTeX, RIS and CSL-JSON.

```bash
claude plugin marketplace add kayquer/citacoes-abnt-skill
claude plugin install citacoes-abnt@citacoes-abnt-skill
```

→ [Rules for each university](https://kayquer.github.io/citacoes-abnt-skill/) · [ABNT standards in force in 2026](https://kayquer.github.io/citacoes-abnt-skill/normas-abnt-vigentes.html)

### ✂️ [deai-text](https://github.com/kayquer/deai-text)

Removes AI writing patterns. Every flagged passage comes with its rule ID, the skill rewrites it and then does a second pass over the rewrite.

<a href="https://github.com/kayquer/deai-text"><img src="./assets/readme/deai-text.svg" width="100%" alt="deai-text before and after: 'possui' and the trailing gerund 'garantindo mais segurança nas transações' are flagged by rules AI-9 and AI-10; the rewrite says the card data no longer goes through the server"></a>

The Portuguese catalog is written from scratch, not translated from English: it catches the trailing gerund, `possui` used instead of `tem` and calques like `alavancar`. The regression suite also tests what should **not** be flagged.

```bash
claude plugin marketplace add kayquer/deai-text
claude plugin install deai-text
```

It also works as a system prompt in any other LLM.

### 💧 [Guardião da Água](https://github.com/kayquer/guardiao_da_agua_js)

<a href="https://kayquer.github.io/guardiao_da_agua_js/"><img src="https://raw.githubusercontent.com/kayquer/guardiao_da_agua_js/HEAD/docs/media/cidade.webp" width="100%" alt="Guardião da Água town with neighborhoods, a reservoir, a water treatment plant and a wind farm"></a>

An educational city-building game about water resources for 6th graders. Students run the town and learn where water comes from, why it runs short or gets polluted and how each choice affects rivers and springs. It is part of Claudia's master's research at Unesp. I built the game, in JavaScript with Babylon.js.

**[▶ Play in the browser](https://kayquer.github.io/guardiao_da_agua_js/)**, nothing to install.

### ⚔️ [Batalha Naval](https://github.com/kayquer/batalha-naval)

The classic Battleship game written in C.

### 🧊 Low poly 3D assets

<a href="https://kkyqr.itch.io"><img src="./assets/readme/itch-kkyqr.png" width="100%" alt="kkyqr profile banner: low poly water tower, single-storey house, yellow ipê tree, maned wolf, rally car, driver, curve sign and wheel"></a>

14 packs of 3D models in glTF/GLB. Thirteen are in the public domain (CC0): free to use, commercial use included, no credit required. Flora Brasil is MIT licensed: also free for commercial use, keeping the LICENSE file. The files and the scripts that generate each model are open on GitHub. Downloads on itch.io are free and donations are optional. Every repository has a README in Portuguese and in English.

| Pack | What's inside | Links |
|---|---|---|
| City Kit | 207 city builder models: buildings, modular roads and terrain, vehicles | [download](https://kkyqr.itch.io/low-poly-city-kit) · [repo](https://github.com/kayquer/kit-cidade-lowpoly) · [▶️ watch](https://www.youtube.com/watch?v=o9hur_gAZ-k) |
| Brazil Buildings | 60 buildings with the look of a Brazilian town | [download](https://kkyqr.itch.io/low-poly-brazil-buildings-kit) · [repo](https://github.com/kayquer/kit-predios-brasil-lowpoly) · [▶️ watch](https://www.youtube.com/watch?v=HUA-u5IVFIA) |
| Brazil Props | 121 nature, street, river and pollution props | [download](https://kkyqr.itch.io/low-poly-brazil-props-kit) · [repo](https://github.com/kayquer/kit-props-brasil-lowpoly) · [▶️ watch](https://www.youtube.com/watch?v=QNr0wf4MUew) |
| Threatened Fauna | 450 species from Brazil's Red Book of threatened fauna | [download](https://kkyqr.itch.io/threatened-brazilian-fauna-low-poly-kit) · [repo](https://github.com/kayquer/kit-fauna-ameacada-lowpoly) · [▶️ watch](https://www.youtube.com/watch?v=-u2Lek6Usvs) |
| Rally Cars Low Poly 3D Models | 89 rally cars with a 64-bit console look | [download](https://kkyqr.itch.io/rally-cars-low-poly-3d-models) · [repo](https://github.com/kayquer/rally-cars-low-poly-3d-models) · [▶️ watch](https://www.youtube.com/watch?v=XoNJRzQnKNc) |
| Low Poly Characters (rigged & animated) | 55 rigged characters with 10 animations | [download](https://kkyqr.itch.io/low-poly-characters-rigged-animated) · [repo](https://github.com/kayquer/low-poly-characters-rigged-animated) · [▶️ watch](https://www.youtube.com/watch?v=eIVCH-eMBsg) |
| Race Track & Street Props Low Poly 3D | 166 rally and town props, with pre-fractured pieces | [download](https://kkyqr.itch.io/race-track-street-props-low-poly-3d) · [repo](https://github.com/kayquer/race-track-street-props-low-poly-3d) · [▶️ watch](https://www.youtube.com/watch?v=m1y0fTx_uLg) |
| Car Wheels & Tires Low Poly 3D Models | 39 wheels, 36 tires and 39 assembled sets | [download](https://kkyqr.itch.io/car-wheels-tires-low-poly-3d-models) · [repo](https://github.com/kayquer/car-wheels-tires-low-poly-3d-models) · [▶️ watch](https://www.youtube.com/watch?v=BOU7LWN9i_E) |
| Retro Town Buildings Low Poly 3D | 71 buildings, shops, car dealerships, service park and country town pieces | [download](https://kkyqr.itch.io/retro-town-buildings-low-poly-3d) · [repo](https://github.com/kayquer/retro-town-buildings-low-poly-3d) · [▶️ watch](https://www.youtube.com/watch?v=m_0bHtdnCqc) |
| Nature & Countryside Low Poly 3D Models | 65 trees, rocks, farm buildings, village, bridges, gantries and Brazilian landscape | [download](https://kkyqr.itch.io/nature-countryside-low-poly-3d-models) · [repo](https://github.com/kayquer/nature-countryside-low-poly-3d-models) · [▶️ watch](https://www.youtube.com/watch?v=KbE7P9F6FmY) |
| Car Parts Low Poly 3D Models | 190 car parts, from stock to full rally build | [download](https://kkyqr.itch.io/car-parts-low-poly-3d-models) · [repo](https://github.com/kayquer/car-parts-low-poly-3d-models) · [▶️ watch](https://www.youtube.com/watch?v=x0bccXSbVB0) |
| Brazil Landmarks Low Poly 3D Models | 40 Brazilian landmarks, eight per region | [download](https://kkyqr.itch.io/brazil-landmarks-low-poly-3d-models) · [repo](https://github.com/kayquer/brazil-landmarks-low-poly-3d-models) · [▶️ watch](https://www.youtube.com/watch?v=vOi3Fbq0D8Y) |
| Agribusiness & Agriculture 3D Props | 77 low poly Brazilian agribusiness models: machinery, crops, cattle, dairy, coffee, cocoa, forestry, energy and a farm diorama | [download](https://kkyqr.itch.io/agribusiness-agriculture-3d-props) · [repo](https://github.com/kayquer/agribusiness-agriculture-3d-props) · [▶️ watch](https://www.youtube.com/watch?v=EY_uq1p_A3Y) |
| Flora Brasil | 79 Brazilian plant species, realistic and low poly, 39 landscapes, 395 GLB models and a browser lab with weather and sound (MIT) | [download](https://kkyqr.itch.io/flora-brasil) · [repo](https://github.com/kayquer/flora-brasil) · [▶️ lab](https://kayquer.github.io/flora-brasil/) |

## 🛠️ Stack

PHP · MySQL · JavaScript · Flutter · C · HTML and CSS · Cloudflare · Git · Claude Code

## 📫 Contact

For the projects, the repository issues are the best place. For anything else, email or LinkedIn. I live in Presidente Prudente, São Paulo, Brazil.

<div align="center">
  <a href="mailto:kayquerocha@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/kayquerotondo/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://www.instagram.com/kayquerotondo/" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
  </a>
  <a href="https://kkyqr.itch.io" target="_blank">
    <img src="https://img.shields.io/badge/itch.io-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="itch.io"/>
  </a>
</div>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=kayquer&color=blue&style=flat-square" alt="Profile views"/>
</div>
