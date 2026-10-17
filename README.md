# DAA Project Work: Algorithm Benchmarking (CPU vs GPU)

End-of-semester group project for **Design and Analysis of Algorithms (DAA)**. The project implements classic algorithms, measures their real-world running time across growing input sizes, and compares the results with theoretical complexity. It also compares CPU and GPU execution.

> **Group:** Group 6
> **Course:** Design and Analysis of Algorithms
> **Institution:** Uganda Christian University <!-- TODO: confirm -->

---

## Algorithms Benchmarked

| Algorithm | Theoretical complexity | Input sizes tested (CPU) |
|---|---|---|
| Vector Addition | O(n) | 1,000 to 10,000,000 |
| Matrix Multiplication | O(n³) | 100 to 2,000 |
| Merge Sort | O(n log n) | 1,000 to 1,000,000 |
| Fibonacci | <!-- TODO: e.g. O(n) iterative / O(2ⁿ) recursive --> | 100 to 10,000 |
| Longest Common Subsequence (LCS) | O(m·n) | 10 to 500 |

<!-- TODO: add or remove rows to match the notebooks, and state which Fibonacci implementation was used. -->

## Repository Structure

```
DAA-Project-Work/
├── Group-DAA-Project2.ipynb                 # TODO: one-line description
├── Group6_DAA_Project.ipynb                 # TODO: one-line description
├── Group6_DAA_Project3.ipynb                # TODO: one-line description
├── Group6_DAA_ProjectCPU_and_GPU_Analysis.ipynb   # CPU vs GPU performance comparison
├── cpu_results.json                         # Raw CPU benchmark timings
└── cpu_benchmark_results.png                # Plot of CPU benchmark results
```

## Methodology

For each algorithm and input size, the benchmark records:

- **Cold time:** the first run, which includes one-off start-up costs.
- **Warm time (mean and standard deviation):** repeated runs after warm-up, which give a stabler estimate.

Results are saved to `cpu_results.json` and plotted in `cpu_benchmark_results.png`.

<!-- TODO: state how many warm runs were averaged, and the timer used (e.g. time.perf_counter). -->

## Results

![CPU benchmark results](cpu_benchmark_results.png)

Some observations from `cpu_results.json`:

- **Merge Sort** is the slowest at scale, taking roughly 19 seconds for 1,000,000 elements, and its time grows slightly faster than linearly, as expected for O(n log n).
- **Matrix Multiplication** scales steeply with matrix size. Warm runs go from about 0.17 ms at 100×100 to about 68 ms at 2000×2000.
- **Vector Addition** stays fast across all sizes, in line with O(n).
- **LCS** time grows with the product of the input lengths, reaching about 0.4 s at length 500.

<!-- TODO: add a short CPU vs GPU summary once you confirm the findings in the CPU_and_GPU_Analysis notebook. -->

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook / JupyterLab, or Google Colab
- <!-- TODO: list libraries actually imported, e.g. numpy, matplotlib, numba, cupy, torch -->
- For the GPU analysis: a CUDA-capable GPU (or a Colab GPU runtime)

### Installation

```bash
git clone https://github.com/Charis-Opol/DAA-Project-Work.git
cd DAA-Project-Work
pip install -r requirements.txt   # TODO: add a requirements.txt, or list packages here
```

### Running the notebooks

```bash
jupyter notebook
```

Open the notebook you want and choose **Run All**. To reproduce the GPU comparison, open `Group6_DAA_ProjectCPU_and_GPU_Analysis.ipynb` on a machine or Colab runtime with a GPU.

## Team

<!-- TODO: list group members -->
- Charis Opol
- ...

## License

<!-- TODO: add a license, or remove this section -->
