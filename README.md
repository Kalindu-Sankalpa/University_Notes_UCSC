<div align="center">
  <h1>UCSC Information Systems — Obsidian Note Vault</h1>
  <p><strong>University of Colombo School of Computing (UCSC)</strong><br />An open, structured Obsidian knowledge base for IS undergraduates</p>
  <p>
    <img src="https://img.shields.io/badge/Made%20with-Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian" />
    <img src="https://img.shields.io/badge/Markdown%20Notes-199-0EA5E9?style=flat-square" alt="199 Notes" />
    <img src="https://img.shields.io/badge/Lecture%20%26%20Past%20Paper%20PDFs-246-10B981?style=flat-square" alt="246 PDFs" />
    <img src="https://img.shields.io/badge/Current%20Coverage-Year%2001%20%26%20Year%2002-F59E0B?style=flat-square" alt="Year 01 & Year 02" />
  </p>
</div>

Handcrafted topic-by-topic Markdown study notes, diagrams, original lecture PDFs, interactive HTML study visualizers, and past papers organized by academic year and semester.

---

## Interactive Study Artifacts Included

In addition to Markdown notes and lecture slides, the vault includes standalone interactive HTML learning tools you can open directly in any browser:

| Interactive Mind Map (`IS1206` / Networking) | B-Tree Insertion & Split Visualizer (`IS2202`) |
| :---: | :---: |
| ![Interactive Mind Map](docs/screenshots/math-mindmap.png) | ![B-Tree Visualizer](docs/screenshots/btree-visualizer.png) |

---

## Vault Contents & Module Directory

| Academic Year | Semester | Markdown Notes | PDFs | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Year 01** | Semester 01 & 02 | 112 | 117 | Complete |
| **Year 02** | Semester 01 & 02 | 86 | 108 | In progress (Sem 02 active) |
| **Past Papers** | Year 01 & Year 02 | 1 | 21 | Growing archive |
| **Years 03 & 04** | — | — | — | Planned |

<details>
<summary><strong>Browse full folder &amp; module tree</strong></summary>

```text
University_Notes_UCSC/
├── Academic Year 01/
│   ├── Semester - 01/
│   │   ├── IS1201 - Programming and Problem Solving
│   │   ├── IS1202 - Computer Systems
│   │   ├── IS1203 - Foundations Of Information Systems
│   │   ├── IS1204 - Fundamentals of Software Engineering
│   │   ├── IS1205 - Introduction to Management
│   │   └── IS1206 - Mathematics for Computing          (+ Artifacts/mindmap.html)
│   └── Semester - 02/
│       ├── IS1208 - Systems Analysis and Design
│       ├── IS1209 - Information Technology Project Management
│       ├── IS1210 - Database Systems
│       ├── IS1211 - Computer Networks
│       ├── IS1212 - Fundamentals of Probability and Statistics
│       ├── IS1213 - Organizational Behavior
│       └── IS1214 - Data Structures and Algorithms
├── Academic Year 02/
│   ├── Semester 01/
│   │   ├── IS2202 - Advanced Data Structures and Algorithms  (+ btree_animation.html)
│   │   ├── IS2203 - Object Oriented Programming
│   │   ├── IS2204 - Information System Security
│   │   ├── IS2205 - Mobile Application Design and Development
│   │   ├── IS2206 - Business Process Management
│   │   └── IS2207 - Electronics and Physical Computing
│   └── Semester 02/
│       ├── IS2208 - Information Systems Management and Strategy
│       ├── IS2209 - Data Management and Governance
│       ├── IS2210 - Applied Data Science
│       ├── IS2211 - UI-UX Design
│       └── IS2212 - Cloud Infrastructure and Applications
└── Past Papers/
    ├── Past Papers.md
    ├── Academic Year 01/ (Semester 01 & Semester 02)
    └── Academic Year 02/ (Semester 01)
```

</details>

Each module folder generally contains:
- **Topic Notes (`.md`)** — concise, structured summaries written for quick revision.
- **Diagrams & Images** — embedded visuals referenced by the notes.
- **Lecture Notes (`.pdf`)** — original lecture handouts and slides.
- **Lesson Plan** — module syllabus and topic breakdown.

---

## Getting Started with Obsidian

This repository is pre-configured as an **[Obsidian](https://obsidian.md)** vault (`.obsidian/` includes appearance, graph view, and workspace settings).

1. **Install Obsidian** from [obsidian.md](https://obsidian.md) (Linux, macOS, Windows, Android, or iOS).
2. **Download or Clone this Repository**:
   ```sh
   git clone https://github.com/Kalindu-Sankalpa/University_Notes_UCSC.git
   ```
   *(Or use **Code → Download ZIP** and extract it locally.)*
3. **Open as Vault**:
   - Launch Obsidian and select **Open folder as vault**.
   - Select the root `University_Notes_UCSC` directory (the folder containing `.obsidian/`, not a sub-folder).
   - Choose **Trust author and enable plugins** if prompted.
4. **Navigate Fast**:
   - Browse modules in the left file explorer, press `Ctrl+O` / `Cmd+O` for quick switcher, or open Graph View to see connected topics.

---

## Contributing

Corrections, missing topic notes, and past papers are always welcome:

1. Fork the repository and create a branch (e.g., `git checkout -b fix/is1210-normalization`).
2. Follow the existing module folder and Markdown naming style.
3. Commit your changes and open a Pull Request.

---

## Disclaimer

These are personal student study notes created for educational purposes and are not official UCSC publications. Always cross-check details with your lecturer's slides and official course materials.
