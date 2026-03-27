# 📊 Sorting Algorithm Visualizer

An interactive web-based visualizer for understanding how classic sorting algorithms work — step by step, in real time.

🔗 **Live Demo:** [sorting-visualizer.netlify.app](#) *(update with your link)*

## 🎯 Overview

This project was built to help CS students and curious learners understand sorting algorithms through animation rather than just code. Watch bars rearrange themselves as Bubble Sort, Merge Sort, Quick Sort, and more do their thing.

## ✨ Features

- Visualizes 6 sorting algorithms in real time
- Adjustable array size (10 – 100 elements)
- Adjustable animation speed
- Color-coded comparisons, swaps, and sorted states
- Step counter and comparison counter
- Fully responsive UI

## 🔢 Supported Algorithms

| Algorithm      | Time Complexity (Avg) | Space Complexity |
|----------------|----------------------|-----------------|
| Bubble Sort    | O(n²)                | O(1)            |
| Selection Sort | O(n²)                | O(1)            |
| Insertion Sort | O(n²)                | O(1)            |
| Merge Sort     | O(n log n)           | O(n)            |
| Quick Sort     | O(n log n)           | O(log n)        |
| Heap Sort      | O(n log n)           | O(1)            |

## 🛠 Tech Stack

- **HTML5** – Structure
- **CSS3** – Animations, transitions, responsive layout
- **Vanilla JavaScript (ES6+)** – Algorithm logic & DOM manipulation

No frameworks. No dependencies. Just the browser.

## 📦 Setup

```bash
# Clone the repo
git clone https://github.com/yourusername/sorting-visualizer.git
cd sorting-visualizer

# Open in browser (no build step needed)
open index.html
# OR serve locally
npx live-server
```

## 📁 Project Structure

```
sorting-visualizer/
├── index.html
├── style.css
├── main.js                  # UI controls & rendering
└── algorithms/
    ├── bubbleSort.js
    ├── selectionSort.js
    ├── insertionSort.js
    ├── mergeSort.js
    ├── quickSort.js
    └── heapSort.js
```

## 🎨 Color Legend

| Color     | Meaning                      |
|-----------|------------------------------|
| 🔵 Blue   | Default / unsorted element   |
| 🟡 Yellow | Elements being compared      |
| 🔴 Red    | Elements being swapped       |
| 🟢 Green  | Element in final sorted position |

## 📸 Screenshot

> *(Add a screenshot or GIF of the visualizer in action here)*

## 💡 What I Learned

- Async/await with `setTimeout` for non-blocking animations
- Translating recursive algorithms (Merge Sort, Quick Sort) into visualizable async steps
- DOM manipulation for performance-critical rendering

## 📄 License

[MIT](LICENSE)
