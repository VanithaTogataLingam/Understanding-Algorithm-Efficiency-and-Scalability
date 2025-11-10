# Assignment 3: Understanding Algorithm Efficiency and Scalability

## Overview

This repository contains a comprehensive implementation and analysis of two fundamental algorithms: **Randomized Quicksort** and **Hash Tables with Chaining**. The project demonstrates both theoretical understanding and empirical validation of algorithm performance under various conditions.

## Table of Contents

- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Implementation Details](#implementation-details)
- [Results](#results)
- [Key Findings](#key-findings)
- [References](#references)

## Project Structure

```
assignment3/
├── algorithm_analysis.py          # Main implementation file
├── README.md                      # This file
├── report.md                      # Detailed analysis report
├── quicksort_comparison.png       # Performance comparison plots
├── hash_table_performance.png     # Hash table analysis plots
└── requirements.txt               # Python dependencies
```

## Requirements

- Python 3.8 or higher
- NumPy 1.20+
- Matplotlib 3.3+
- SciPy 1.7+

## Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd assignment3
```

2. Install required packages:
```bash
pip install numpy matplotlib scipy
```

Or use the requirements file:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Complete Analysis

Execute the main script to run all experiments and generate visualizations:

```bash
python algorithm_analysis.py
```

This will:
1. Compare Randomized vs Deterministic Quicksort on various input distributions
2. Analyze hash table performance across different sizes
3. Generate performance plots saved as PNG files
4. Print detailed analysis results to console

### Quick Start Example

```python
from algorithm_analysis import RandomizedQuicksort, HashTableChaining

# Sort an array using Randomized Quicksort
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr = RandomizedQuicksort.sort(arr.copy())
print(f"Sorted: {sorted_arr}")

# Use Hash Table
hash_table = HashTableChaining(initial_capacity=16)
hash_table.insert("key1", "value1")
hash_table.insert("key2", "value2")
result = hash_table.search("key1")
print(f"Found: {result}")
```

## Implementation Details

### Part 1: Randomized Quicksort

**Key Features:**
- **Random Pivot Selection**: Uniform random selection from current subarray
- **Average-Case Complexity**: O(n log n) with high probability
- **Edge Case Handling**: Properly handles empty arrays, sorted arrays, and duplicates
- **Comparison with Deterministic**: First-element pivot selection for baseline

**Algorithm:**
```
1. If array has ≤ 1 element, return
2. Select pivot uniformly at random
3. Partition array around pivot
4. Recursively sort left and right partitions
```

**Test Scenarios:**
- Random arrays (best case for both algorithms)
- Already sorted arrays (worst case for deterministic)
- Reverse-sorted arrays (worst case for deterministic)
- Arrays with repeated elements (stress test)

### Part 2: Hash Table with Chaining

**Key Features:**
- **Universal Hashing**: h(k) = ((a·hash(k) + b) mod p) mod m
- **Collision Resolution**: Separate chaining with linked lists
- **Dynamic Resizing**: Doubles capacity when load factor exceeds 0.75
- **Operations**: O(1) expected insert, search, and delete

**Hash Function:**
```
p = 2^31 - 1 (large prime)
a, b = random from [1, p-1] and [0, p-1]
h(k) = ((a × hash(k) + b) mod p) mod m
```

**Load Factor Management:**
- Threshold: α = 0.75
- Resize trigger: n/m > 0.75
- Resize strategy: Double capacity and rehash all entries

## Results

### Quicksort Performance

| Input Type | Size | Randomized (s) | Deterministic (s) | Speedup |
|------------|------|----------------|-------------------|---------|
| Random     | 5000 | 0.017          | 0.009             | 0.5x    |
| Sorted     | 5000 | 0.011          | 0.650             | 59x     |
| Reverse    | 5000 | 0.014          | 1.080             | 77x     |
| Repeated   | 5000 | 0.147          | 0.138             | ~1x     |

**Key Observation**: Randomized Quicksort maintains consistent O(n log n) performance across all input types, while deterministic approach degrades to O(n²) on sorted/reverse-sorted inputs.

### Hash Table Performance

| Elements | Load Factor | Insert (µs) | Search (µs) | Delete (µs) | Max Chain |
|----------|-------------|-------------|-------------|-------------|-----------|
| 100      | 0.293       | 3.11        | 0.55        | 0.82        | 2         |
| 1,000    | 0.366       | 3.02        | 0.69        | 0.80        | 2         |
| 10,000   | 0.458       | 3.52        | 0.81        | 0.89        | 8         |

**Key Observation**: All operations maintain constant time regardless of table size, confirming O(1) expected complexity.

## Key Findings

### 1. Randomization Eliminates Worst-Case Inputs
- Random pivot selection prevents adversarial input patterns
- Performance is consistent across all input distributions
- Trade-off: ~2x overhead on random inputs vs 50-75x speedup on pathological cases

### 2. Universal Hashing Effectiveness
- Load factors maintained well below threshold (< 0.5)
- Maximum chain lengths scale as O(log n / log log n)
- Dynamic resizing prevents performance degradation

### 3. Theoretical vs Empirical Alignment
- Randomized Quicksort: Empirical results match O(n log n) prediction
- Deterministic Quicksort: Empirical O(n²) observed on sorted inputs
- Hash Tables: Constant-time operations confirmed experimentally

### 4. Practical Implications

**Use Randomized Quicksort when:**
- Input distribution is unknown or potentially adversarial
- Guaranteed O(n log n) average performance is critical
- In-place sorting with O(log n) space is acceptable

**Use Hash Tables when:**
- Fast lookups are paramount (O(1) vs O(log n) for trees)
- Insert/delete operations are frequent
- Memory usage proportional to elements is acceptable

## Visualizations

### Quicksort Comparison
![Quicksort Comparison](quicksort_comparison.png)

Shows performance across four input distributions:
- Top-left: Random arrays (both algorithms comparable)
- Top-right: Sorted arrays (deterministic fails catastrophically)
- Bottom-left: Reverse-sorted arrays (deterministic degrades)
- Bottom-right: Repeated elements (both algorithms handle well)

### Hash Table Performance
![Hash Table Performance](hash_table_performance.png)

Demonstrates:
- Left: Constant-time operations across all table sizes
- Right: Load factor growth with automatic resizing

## Theoretical Analysis

### Randomized Quicksort Average Case

Using indicator random variables:

```
E[X] = Σ Σ E[X_ij]  (for all i < j)
     = Σ Σ 2/(j - i + 1)
     = O(n log n)
```

**Intuition**: Random pivot ensures average O(n/2) partitions, leading to log n recursion depth.

### Hash Table Expected Time

Under simple uniform hashing with load factor α = n/m:

- **Unsuccessful search**: Θ(1 + α)
- **Successful search**: Θ(1 + α/2)
- **Insert**: Θ(1) with prepending
- **Delete**: Θ(1 + α)

When α is bounded (via resizing), all operations are O(1).

## Running Individual Components

### Test Randomized Quicksort Only
```python
from algorithm_analysis import PerformanceAnalyzer

sizes = [100, 500, 1000]
results = PerformanceAnalyzer.compare_quicksorts(sizes)
PerformanceAnalyzer.plot_results(sizes, results)
```

### Test Hash Table Only
```python
from algorithm_analysis import PerformanceAnalyzer

PerformanceAnalyzer.analyze_hash_table_performance()
```

## Code Quality

- **Type Hints**: Full type annotations for clarity
- **Documentation**: Comprehensive docstrings
- **Modularity**: Separate classes for each algorithm
- **Testing**: Automated performance comparisons
- **Minimal Comments**: Self-documenting code structure

## Author

Course: Algorithm Analysis  
Assignment: Understanding Algorithm Efficiency and Scalability  
Date: November 2025

## References

1. Cormen, T. H., et al. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
2. Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
3. Knuth, D. E. (1998). *The Art of Computer Programming, Volume 3*. Addison-Wesley.
4. Carter, J. L., & Wegman, M. N. (1979). Universal classes of hash functions. *JCSS*, 18(2), 143-154.

## License

This project is submitted as coursework for educational purposes.
