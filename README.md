# Sentiment104 Dataset Analysis with Naive Bayes (Sentence Classification)

This project is part of my Week 1 learning journey in Generative AI. 
I implemented a probabilistic classifier to analyze the Sentiment140 dataset.

## Key Learnings:
- **Laplace Smoothing:** Why adding `+1` to the numerator and `+VocabSize` to the denominator is essential for accuracy.
- **Log-Probabilities:** Handling numerical underflow when multiplying tiny decimals.
- **Data Normalization:** Overcoming bias in imbalanced class sizes.

## Results:
- **Baseline Accuracy:** 85.55% (using full Laplace Smoothing)
- **Without Normalization:** Observed a 5% drop (80.35%) in performance.
