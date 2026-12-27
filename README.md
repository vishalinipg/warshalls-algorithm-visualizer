<div align="center">

# Warshall's Algorithm Visualizer

**Compute and visualize the transitive closure of a directed graph right in your browser.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

[Features](#features) · [Screenshots](#screenshots) · [How It Works](#how-it-works) · [Architecture](#architecture) · [Getting Started](#getting-started)

</div>

---

## Overview

In a directed graph, knowing whether vertex `A` can reach vertex `B` directly is easy—knowing whether `A` can reach `B` **through any chain of intermediate vertices** is the **transitive closure**.

This single-page web app lets you enter an adjacency matrix (`1` for an edge, `0` for no edge) and instantly computes the reachability matrix using **Warshall's Algorithm**, clearly highlighting newly discovered indirect paths.

---

## Features

- **Dynamic Matrix Sizes** — Switch between `3×3`, `4×4`, `5×5`, and `6×6` graphs.
- **Smart Binary Input** — Accepts only `0` and `1`, handles pasted values safely, and clears stale results on edit.
- **Visual Path Highlighting** — Distinguishes between no path (`0`), existing edges (`1`), and newly discovered indirect paths.
- **One-Click Presets** — Load the built-in `4×4` example graph or reset to all zeros anytime.
- **Responsive & Accessible** — Mobile-friendly grid layout with row/column labels, keyboard focus rings, ARIA labels, and live status announcements.
- **Zero Setup** — Pure client-side app; open `index.html` and run.

---

## Screenshots

| Input Matrix & Controls | Transitive Closure Output |
| :---: | :---: |
| ![Input Matrix](assets/screenshot-input.png) | ![Transitive Closure Output](assets/screenshot-result.png) |
| *Editable adjacency matrix with labeled vertices* | *Computed result highlighting newly discovered paths* |

---

## How It Works

Warshall's algorithm checks every vertex `k` as a possible intermediate stop between every pair of vertices `(i, j)`:

```js
for (let k = 0; k < n; k++) {
    for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
            reach[i][j] = reach[i][j] || (reach[i][k] && reach[k][j]);
        }
    }
}
```

- **Time Complexity:** `O(V³)`
- **Space Complexity:** `O(V²)`
- **Note:** Computes paths of length **≥ 1** (standard transitive closure). A vertex only reaches itself if a cycle leads back to it.

---

## Architecture

Everything runs locally in the browser inside a single `index.html` file:

```mermaid
flowchart LR
    U["User Input<br/>(Size / Cells / Buttons)"] --> G["DOM Matrix Builder<br/>generateInputMatrix()"]
    G --> V["Binary Sanitizer<br/>input & paste listeners"]
    V --> R["State Reset<br/>hideOutput()"]
    U -->|"Compute"| A["Warshall's Engine<br/>runWarshall()"]
    A --> O["Output Renderer<br/>renderOutputMatrix()"]
    O --> L["Visual Grid & Legend<br/>+ aria-live status"]
```

---

## Tech Stack

| Technology | Role |
| :--- | :--- |
| **HTML5** | Semantic page structure, accessible form controls, and inline SVG favicon |
| **CSS3** | Glassmorphism panels, background pattern, and smooth cell transitions |
| **JavaScript (ES6+)** | Matrix generation, input validation, Warshall's algorithm, and DOM rendering |
| **Tailwind CSS** | Responsive utility-first styling via CDN |
| **Inter** | Clean typography with system font fallbacks |

---

## Getting Started

No build tools or package installation required.

1. **Clone the repository**
   ```bash
   git clone https://github.com/vishalinipg/warshalls-algorithm-visualizer.git
   ```
2. **Open the app**
   ```bash
   cd warshalls-algorithm-visualizer
   ```
   Open `index.html` in any modern web browser.

---

## Project Structure

```text
warshalls-algorithm-visualizer/
├── index.html     # Complete app (UI, styles, and Warshall's algorithm logic)
├── README.md      # Project documentation
└── LICENSE        # MIT License
```

---

## Contributing

Contributions are welcome! Feel free to fork the repository, make your changes, and open a pull request.

For major changes, please open an issue first to discuss what you'd like to update.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](https://github.com/vishalinipg/warshalls-algorithm-visualizer/blob/main/LICENSE) file on GitHub for details.
