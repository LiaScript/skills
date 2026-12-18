# Existing templates

Repositories tagged with the GitHub topic `liascript-template` (snapshot 2026-12, year = last push). Before building a new template, check whether one of these already does the job. If it does, point the user to it; its `README.md` shows the macros. If it covers only part of the request, propose a contribution to that repository or a small extra template that the course imports alongside it.

```bash
# read the header (macros) and the examples, HEAD is the default branch:
curl -s https://raw.githubusercontent.com/OWNER/REPO/HEAD/README.md
```

Import it with `import: https://raw.githubusercontent.com/OWNER/REPO/BRANCH/README.md`, where `BRANCH` is the default branch (`main` or `master`) or a tag. Do not copy a pinned import line from a README unchecked: a few point to a tag that was never pushed or contain `/blob/` (404). Test it with `curl -sI URL`.

New templates appear all the time, so also search live. `fork:true` is needed, GitHub leaves forks out otherwise:

```bash
gh api -X GET --paginate search/repositories -f q='topic:liascript-template fork:true' -f per_page=100 \
  --jq '.items[] | "\(.html_url)  \(.description)"'
# without gh (100 per page, continue with &page=2):
curl -s 'https://api.github.com/search/repositories?q=topic:liascript-template+fork:true&per_page=100'
```

## Programming languages and code execution

| Repository | What it does |
|---|---|
| LiaTemplates/Pyodide | Python in the browser (Pyodide), 2026 |
| LiaTemplates/Skulpt | Python tutorials with Skulpt, 2026 |
| LiaTemplates/PyScript | PyScript, 2022 |
| LiaTemplates/BiwaScheme | Scheme: run and edit code, interactive terminal, async code with sleep and timers, 2026 |
| LiaTemplates/Tau-Prolog | Prolog (Tau-Prolog), 2026 |
| LiaTemplates/Curiosity-Prolog | Prolog (curiosity-driven), 2019 |
| LiaTemplates/JSCPP | C++ interpreter JSCPP, 2019 |
| LiaTemplates/Lua | Lua interpreter and VM, 2026 |
| LiaTemplates/qalb | Arabic Lisp dialect, 2026 |
| LiaTemplates/elm-guida | Elm: compile and run programs, REPL (Guida compiler in the browser), 2026 |
| LiaTemplates/ProcessingJS | Processing.js sketches, 2020 |
| LiaTemplates/p5js | p5.js sketches in the terminal (instance mode: `p5.setup = …`): stop button, console input, errors with line number, projects with several files, 2026 |
| LiaTemplates/tiny-turtle | Turtle graphics in JavaScript on a canvas, optional command line, 2026 |
| LiaTemplates/WebDev | HTML/CSS/JS web development, 2019 |
| LiaTemplates/Algebrite | Computer algebra system (CAS), 2026 |
| LiaScript/CodeRunner | Server that runs code snippets in many languages, 2026 |
| LiaTemplates/BlocklyCode | Blockly blocks synced with Python/JS code, turtle graphics, step mode, 2026 |
| jh-488/lia-blockly | Python ↔ Blockly blocks, 2026 |
| LiaTemplates/ScratchBlocks | Scratch 3 blocks and stage in code blocks, 2026 |
| LiaTemplates/ExplainGit | Interactive git visualisation, 2026 |
| LiaTemplates/linux-shell | Simulated Linux shell: file system, users and permissions, processes, services, packages, python3/nodejs/gcc, 2026 |

## Databases and queries

| Repository | What it does |
|---|---|
| LiaTemplates/SQLite | SQLite via sql.js: create, query, import, export, 2025 |
| LiaTemplates/PGlite | PostgreSQL (PGlite), 2026 |
| LiaTemplates/DuckDB | DuckDB, 2026 |
| LiaTemplates/AlaSQL | In-memory SQL, also on JSON, 2020 |
| LiaTemplates/PouchDB | PouchDB / NoSQL code blocks, 2025 |
| LiaTemplates/Redis | Redis, 2025 |
| LiaTemplates/Comunica | Semantic web: SPARQL on endpoints or own RDF data, query plans, RDFS/OWL reasoning, SHACL validation, RDF drawn as a graph, 2026 |
| LiaTemplates/dbdiagram | Entity-relationship diagrams (dbdiagram), 2025 |

## Diagrams, math and visualisation

| Repository | What it does |
|---|---|
| LiaTemplates/mermaid_template | Mermaid diagrams, shown directly or editable, also in dark mode, 2026 |
| LiaTemplates/plantUML | PlantUML diagrams as SVG or PNG, also editable; drawn by the plantuml.com server, 2026 |
| LiaTemplates/drawio | draw.io / diagrams.net: show a diagram from a code block or a `*.drawio` file, edit its XML live, or the full draw.io editor, shared in a classroom, 2026 |
| LiaTemplates/Tikz-Jax | TikZ to image, also live-coding, 2024 |
| LiaTemplates/Vega | Vega and Vega-Lite charts from JSON, shown directly or editable, JSON errors marked in the editor, dark mode, 2026 |
| LiaTemplates/JSXGraph | Dynamic geometry and function plots in JavaScript or JessieCode, also in hand-drawn styles (pencil, chalk, watercolor, felt), 2026 |
| MINT-the-GAP/lia-coordinate | Interactive coordinate systems (JSXGraph), 2026 |
| LiaTemplates/GGBScript | Subset of GeoGebra script, 2025 |
| LiaTemplates/VTK | Scientific 3D visualisation with vtk.js, shown directly or editable, volume data sets from a URL, 2026 |
| LiaTemplates/SpreadSheet | Spreadsheets (jspreadsheet), 2025 |

## Science, engineering and hardware

| Repository | What it does |
|---|---|
| LiaTemplates/AVR8js | Arduino (AVR) simulator, 2026 |
| LiaTemplates/AVR-gcc | Compile Arduino sketches in the browser (avr-gcc as WebAssembly, core and common libraries) and flash them onto a real Uno, Nano, Mega, UNO WiFi Rev2 or Circuit Playground over Web Serial/WebHID, board detected by USB id, serial monitor, several files, 2026 |
| LiaTemplates/netswarm-simulator | Arduino sketches in an interpreter, serial output only, no board or pins (for those: AVR8js), 2019 |
| LiaTemplates/MicroBit-Simulator | micro:bit simulator, 2025 |
| LiaTemplates/WebSerial | Code editor ↔ real device via Web Serial, 2025 |
| LiaTemplates/DigiSim | Digital circuit simulation (SimcirJS), 2026 |
| LiaTemplates/KarnaughMap | Karnaugh maps (2–4 variables): draw loops, read off DNF/CNF, compare with a minimal solution, 2026 |
| LiaTemplates/Lia-Circuits | Build, switch and measure electric circuits in 2D, with pictures or circuit symbols, 2026 |
| LiaTemplates/ROS2Sim | Simulated ROS 2 graph (Jazzy): terminals, turtlesim, tf, RViz, bags, TurtleBot3, 2026 |
| LiaTemplates/mec2 | 2D mechanics / physics simulation, 2020 |
| herbigm/ChemfigJS | Molecular formulas like LaTeX chemfig, 2025 |
| herbigm/ChemmacrosJS | Chemistry notation like LaTeX chemmacros, 2025 |
| LiaTemplates/KekuleJS | Molecules in 2D and 3D (SMILES, MOL, CML, XYZ, PDB, CIF, …), structure editor, quiz that checks a drawn structure, periodic table (Kekule.js), 2026 |
| LiaTemplates/Lia-ChemLab | Chemistry lab to experiment freely: add substances, measure, rewind the reaction; computed from thermodynamic data, SVG and 3D, 2026 |
| LiaTemplates/PeriodicTable | Periodic table, 2026 |
| LiaTemplates/jscad | Parametric 3D CAD (JSCAD), 2025 |
| LiaTemplates/gcode-preview | 3D preview of G-code (3D printing, CNC): step through layers, replay the print, editable code, files from a URL or by drag and drop, 2026 |
| LiaTemplates/three.js | 3D scenes and buildings with floor plan and section views, 2026 |
| LiaTemplates/aframe | 3D scenes (A-Frame), also editable; 3D models to rotate or to place in the room (AR), 360° images and videos, 2026 |
| LiaTemplates/Pannellum | 360° panoramas with hotspots, virtual tours with several scenes, 360° videos, 2026 |
| LiaTemplates/TensorflowJS | Machine learning (TensorFlow.js), 2019 |
| LiaTemplates/TextAnalysis | Text metrics, 2021 |
| LiaTemplates/ABCjs | Sheet music in ABC notation: render, edit, play with a cursor, also inline in a sentence or as a play button only (ear training), transpose, guitar tablature, 2026 |

## Content, media and storytelling

| Repository | What it does |
|---|---|
| LiaTemplates/Wikimedia | Wikimedia content with title, license and attribution, 2026 |
| LiaTemplates/Wictionary | Words with live Wiktionary tooltips, 2026 |
| LiaTemplates/citations | Citations and bibliographies from BibTeX, a DOI or a `.bib` file, in any CSL style (APA, IEEE, Harvard, DIN 1505-2, …) and language, 2026 |
| LiaTemplates/ORCID | Author names linked to their ORCID iD, live profile cards and publication lists, 2026 |
| LiaTemplates/BeforeAndAfter | Before/after image slider, 2024 |
| LiaTemplates/Chat-Simulation | Simulated chat from JSON, 2025 |
| LiaTemplates/pixijs | Branching picture stories: scenes, dialog, choices, sound (PixiJS), 2026 |
| LiaTemplates/virtual-speaker | Animated avatars that speak the narration, 2026 |
| LiaTemplates/LiveEdit-Embeddings | Embedded LiaScript LiveEditor examples, 2025 |

## Quizzes and exercises

| Repository | What it does |
|---|---|
| LiaTemplates/Random | Quiz bank: show a random selection of quizzes (or other blocks) on a slide, optionally only unsolved ones, 2026 |
| LiaTemplates/Speech-Recognition-Quiz | Quizzes that check spoken text, 2025 |
| MichaelMarkert/LiaScript_DragAndDrop_Template | Drag-and-drop exercises, 2025 |
| MINT-the-GAP/lia-kachel | Drag-and-drop tile quizzes with touch support, 2026 |
| MINT-the-GAP/lia-marker | Text highlighting and marker quiz, 2026 |
| MINT-the-GAP/lia-Mathe | Fraction quizzes with circle/rectangle visuals, 2026 |
| MINT-the-GAP/lia-orthography | Orthography exercises, 2026 |
| MINT-the-GAP/lia-canvas-ocr | Handwriting canvas with LaTeX OCR, 2026 |
| MINT-the-GAP/lia-DynFlex | Resizable flex containers with quiz elements, 2026 |
| MINT-the-GAP/lia-timer | Reveal the solution after a timer, 2026 |
| MINT-the-GAP/lia-freeze-v2 | Submission link with state snapshot and freeze, 2026 |

## Presentation, navigation and classroom

| Repository | What it does |
|---|---|
| LiaTemplates/Fullscreen | Hide the nav bar in fullscreen presentations, 2022 |
| MINT-the-GAP/lia-board-mode | Full-width presentation layout, font-size slider, 2026 |
| MINT-the-GAP/lia-annotation | Pen/eraser annotation overlay for live presentations, 2026 |
| MINT-the-GAP/lia-navigation | Collapsible navigation with bookmarks, 2026 |
| LiaTemplates/reference-jump | Jump to a section and highlight an element, 2026 |
| LiaTemplates/CollaborativeDrawing | Shared whiteboards in a LiaScript classroom, 2026 |
| edrys-labs/lia-edrys | Embed edrys modules in a course; also runs a LiaScript template as an edrys module, 2026 |
