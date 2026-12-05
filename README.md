# Bubble Sort Visualizer

Web page that shows the Bubble Sort algorithm step by step: type a list of numbers and watch each comparison and swap until the list is sorted.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Live demo:** [pancosta.noprumo.workers.dev/bubble-sort](https://pancosta.noprumo.workers.dev/bubble-sort/)

![Bubble Sort Visualizer](https://github.com/Pancosta/bubbleSortVisualizer/assets/25846267/c20acd00-0844-4068-8864-996f20206b95)

## How it works

Bubble Sort repeatedly compares adjacent elements and swaps them when they are out of order. After each pass, the largest remaining element "bubbles up" to the end of the list; the algorithm stops when a full pass makes no swaps. It is simple and inefficient (O(n²)), which makes it a good teaching example.

The visualizer:

1. Reads the numbers typed in the input (e.g. `5, 3, 8, 1`).
2. Runs Bubble Sort with `async`/`await`, pausing one second per step.
3. Highlights the pair being compared and the swaps as they happen.

## Usage

No build step. Clone the repository and open `index.html` in the browser.

```bash
git clone https://github.com/Pancosta/bubbleSortVisualizer.git
```

## Context

Algorithms and Data Structures course project.

## Authors

Gustavo Dantas and Suelen Salvino.
