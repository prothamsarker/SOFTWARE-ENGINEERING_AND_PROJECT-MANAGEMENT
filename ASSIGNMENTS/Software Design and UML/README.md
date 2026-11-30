# UML Modeling Visualizer

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_Visualizer-blue?style=for-the-badge)](https://prothamsarker.github.io/UML-Modeling-Visualizer/)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Active-success?style=for-the-badge)](https://prothamsarker.github.io/UML-Modeling-Visualizer/)

> **👉 Click here to launch the live interactive app:**  
> ### [🔗 https://prothamsarker.github.io/UML-Modeling-Visualizer/](https://prothamsarker.github.io/UML-Modeling-Visualizer/)

---

An interactive educational single-file web application for Software Engineering, built strictly following the object-oriented modeling notation and principles in:
> **Timothy C. Lethbridge & Robert Laganière**, *Object-Oriented Software Engineering: Practical Software Development using UML and Java*, McGraw-Hill (2nd Edition, 2005).

---

## 🎯 Project Overview & Academic Accreditation

- **Course:** Software Engineering and Project Management
- **Topic:** Software Design and Object-Oriented Modeling (UML)
- **Author:** Protham Sarker
- **Student ID:** IT23027
- **Department:** Department of Information and Communication Technology (ICT)
- **Institution:** Mawlana Bhashani Science and Technology University (MBSTU)
- **Source File:** [index.html](./index.html)
- **Live Deployment:** [https://prothamsarker.github.io/UML-Modeling-Visualizer/](https://prothamsarker.github.io/UML-Modeling-Visualizer/)

---

## 🖥️ Running Scenario: "Text Editor Opening a File"

To facilitate direct comparison of how the different UML views represent different facets of the same software system, all six diagrams model the **identical running domain**: a user selecting and opening a file inside a desktop text editor.

### The Six UML Diagrams

| Diagram View | UML Category | Primary Semantic Focus | Key Elements & Notation Modeled |
| :--- | :--- | :--- | :--- |
| **1. Use Case Diagram** | Functional / Behavioral | User goals & system boundaries | Actor (`User`), System Boundary box, Base use case (`Open File`), Specialization (`Open Recent File`), Mandatory inclusion `«include»` (`Read File Content`, `Detect Encoding`), Conditional extension `«extend»` (`Display Encoding Warning`). |
| **2. Class Diagram** | Structural / Domain | Object structure & relationships | 7 Classes/Interfaces across 3 compartments with `+` public and `-` private visibility: `EditorWindow`, `DocumentManager`, `TextDocument`, `«interface» FileStorage`, `LocalDiskStorage`, `EncodingDetector`, and `RecentFilesList`. Demonstrates **Association** (`1` to `0..*`), **Aggregation** (hollow diamond), **Composition** (filled diamond), **Realization** (dashed line with hollow triangle), and **Dependency** (dashed line with open arrow). |
| **3. Sequence Diagram** | Dynamic / Interaction | Time-ordered object collaboration | 4 Lifelines (`:EditorWindow`, `:DocumentManager`, `:FileStorage`, `:TextDocument`), activation rectangles, synchronous call arrows, dashed return arrows, self-call loops, and an `alt [condition] / [else]` fragment frame dividing the successful read flow from the `FileNotFoundException` flow. |
| **4. State Diagram** | Dynamic / Lifecycle | State machine simulation | 6 States (`Closed`, `Opening`, `ActiveClean`, `ActiveModified`, `Saving`, `Closing`) plus Initial (`●`) and Final (`⦿`) pseudo-states. Formal UML labels: `event [guard] / action`. Includes opposing curved trajectories and an interactive simulation engine to step through the lifecycle. |
| **5. Activity Diagram** | Behavioral / Workflow | Control & concurrency flow | Initial node, rounded action nodes, decision diamond with mutually exclusive guards, fork bar and join bar executing concurrent parallel streams (charset detection & metadata extraction), flow final node (`⨂`), and activity final node (`⦿`). |
| **6. Package Diagram** | Architectural Structure | High-level subsystem layering | Tabbed package folder notation across four architectural tiers: `ui`, `domain`, `persistence`, and `util`. Connected via dashed `«use»` dependency arrows adhering to Lethbridge & Laganière strict/relaxed layering rules. |

---

## ⚙️ Interactive Features & Architecture

- **Single-File Zero-Dependency Design:** Pure HTML5, CSS3, and modern vanilla JavaScript inline. No external libraries, no frameworks, no CDNs, and no build pipeline.
- **Data-Driven Math Connector:** Line-clipping algorithms compute exact border intersection coordinates for rectangles, ellipses, and diamonds, supporting quadratic Bezier bends, multiplicities, and user-space markers.
- **Live State Machine Simulation:** Testable simulator in the toolbar with dynamic event dispatching and visual pulse highlights.
- **Sequence Step-Through Player:** Prev, Step, Play (~900ms auto-advance), and Show All controls, complete with keyboard arrow navigation (`←` / `→`).
- **Interactive UML Cheat Sheet & Quiz Mode:** Built-in modal cheat sheet detailing all relationship symbols from Lethbridge & Laganière (2005) and a 5-question multiple choice knowledge quiz with instant feedback.
- **Standalone SVG & PNG Exporter:** Client-side CSS resolver and 2x retina canvas renderer to export standalone diagrams directly to `.svg` and `.png`.
- **Full Responsive & Theming Support:** Supports Light and Dark themes respecting `prefers-color-scheme` with manual toggle and system font typography.

---

## 🚀 How to Run Locally

Simply double-click `index.html` or drag it into any modern web browser:
```bash
# Optional local web server:
python -m http.server 8000
# or
npx serve .
```

---

## 🌐 Live URL
- **Live Interactive Web App:** [https://prothamsarker.github.io/UML-Modeling-Visualizer/](https://prothamsarker.github.io/UML-Modeling-Visualizer/)
- **Repository Path:** [`ASSIGNMENTS/Software Design and UML/`](https://github.com/prothamsarker/SOFTWARE-ENGINEERING_AND_PROJECT-MANAGEMENT/tree/main/ASSIGNMENTS/Software%20Design%20and%20UML)
