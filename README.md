# Lumen C Compiler

Mohamed Ashraf Mohamed · 241005870  
Instructor Dr. Gouda Ismail · Teaching assistant Mohamed Foaud

## Use the app

Open Lumen.html in a current desktop browser with WebAssembly enabled. The page works offline. Run demo starts with the scanner and executes the lecture program after the last successful analysis step. Open editor lets you choose your own source. Help lists the supported C subset and resource limits.

Open Code Guide to start at the project map. Each source file has a description, its inputs and outputs, and expandable sections. Select a function to isolate its definition. Back to the guide restores the previous section. The engine card inspects the exports of the live WebAssembly binary.

Compiler flow follows the lecture program. Worked examples shows actual records for ten fixed programs, including five errors with runnable corrections. Test results contains the full suite and its rerun controls. Neither the worked examples nor the test suite replaces the open document. The line numbers there refer to the individual files in this folder. The comment at the top of the standalone HTML maps each module to its position in that file.

## Build and verify

From this folder, use Python 3.10 or later. Building uses the standard library. Browser verification additionally needs Playwright and Chromium. If a compatible browser is already installed, you can set the CHROMIUM environment variable to its executable path.

~~~sh
python build.py
python -m pip install playwright
python -m playwright install chromium
python verify.py
~~~

The build writes Lumen_Studio_v2.html in the parent folder. Verification builds the page, opens it in offline Chromium, runs the test programs, exercises the controls, then updates summary.json and results.json and rebuilds the page after success. Keep the source folder separate from any independent copy you want to retain.

## Course

Systems Programming · CCS3202  


## Source map

| File | Purpose |
| --- | --- |
| compiler.js | Grammar, extended scanner, parser, leftmost derivation, translation and type annotations |
| bridge.js | UTF-8 exchange with the Rust WebAssembly engine |
| engine.wasm | Original compiled engine for the scanner, checks, local optimizations and execution |
| trace.js | Token and rule validation, replay records and tick indexes |
| editor.js | Source state, worker execution, diagnostics and inspector data |
| playback.js | Playback timing, phase explanations and execution gate |
| grammar.js | Production lookup, usage and navigation |
| start.js | Startup and the lecture example |
| guide.js | Theme, source index and test report |
| checks.js | Test generator, output comparisons and coverage checks |
| examples.json | 105 example programs, plus the demo added by start.js at startup |
| layout.html, studio.css | Page template and appearance |
| chapters.json | Module descriptions, input and output contracts and section anchors |
| index.json | JavaScript function paths, line ranges and comments used by the source browser |
| build.py, verify.py | Packaging and offline integration checks |
| summary.json, results.json | Measured coverage and one record per tested program |
| aastmt.webp | Supplied academy crest |
| *.woff | Original Inter and Noto Mono font files. Font notices are in layout.html under Help. |

After changing JavaScript definitions, update the affected entries in index.json. Each entry gives the qualified name, first and last line inclusive, and explanation. Section anchors in chapters.json name unique functions within each file. The build resolves those anchors and checks the first line of each indexed function. It extracts Python definitions directly from the source. The JavaScript count includes named functions and variables bound to arrow functions. Anonymous callbacks and event handlers are excluded.

The supplied page contained the compiled Rust engine without the original Rust project. This package retains the engine byte for byte. The Python scripts in this edition assemble and verify the site. No Python process runs when the user opens the page.

## Verification scope

The Test results chapter counts 1,549 programs. This includes 106 examples, 24 targeted behaviors, 8 diagnostic cases and 1,411 bounded arithmetic cases. An expected rejection passes when the correct diagnostics occur and execution remains blocked. The suite checks all 140 production alternatives and both timeline indexes across 309,257 positions. It checks the lecture example for the expected intermediate folding records and three propagations.

The separate browser checks cover every lecture-demo step, a rendered example of all 18 frame types, error stops, cancellation, edits, input, a timed automatic run and navigation at eight viewport sizes. Additional checks compare every numbered section and function to the original source and test the ten worked examples and five repairs. These checks are separate from the program total. This finite suite does not cover every possible input, browser, branch or internal engine state.
