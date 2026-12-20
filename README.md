# BugScope – Bug Identification & Diagnosis

An ML-based log analyser that groups thousands of repetitive error logs
into a few distinct bug types, reducing manual log-reading effort.

## How it works
1. Log collection
2. Data cleaning (remove IDs, numbers, symbols)
3. TF-IDF vectorization
4. K-Means clustering
5. Bug labelling & evaluation

## Dataset
2,000 synthetic log messages across 8 bug categories: API rate limit,
authentication failure, null pointer, out of memory, database timeout,
disk full, file not found, invalid input.

## Results
- 89.4% of logs correctly labelled
- 91.3% cluster purity

## Tech stack
Python, scikit-learn (TF-IDF, K-Means), dashboard for visualization

## Limitations & future scope
- Tested on synthetic data only; next step is real-world logs
- K is chosen manually; plan to select it automatically
- Labels are keyword-based; plan to add LLM-based explanations

## Team
Built with team members at MCKV Institute of Engineering.
