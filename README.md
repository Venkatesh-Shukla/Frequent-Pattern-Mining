# Frequent Pattern Mining: Faster Apriori and ECLAT

Python implementations of Apriori and ECLAT, benchmarked against the [PAMI](https://github.com/UdayLab/PAMI) library. This work comes from my research assistantship in pattern mining at the University of Aizu, Japan (remote, May to Aug 2025).

## Notebooks

| Notebook | What it covers |
|---|---|
| [`Ap_and_ECLAT_(1).ipynb`](<Ap_and_ECLAT_(1).ipynb>) | Apriori using prefix groups and transaction-ID set intersection, plus ECLAT. Compares runtime, memory and pattern counts with PAMI at 10 support thresholds. |
| [`new_apriori.ipynb`](new_apriori.ipynb) | Bitmap-based Apriori that stores only single-item bitmaps and counts support with bitwise AND and popcount. Compared with PAMI's FP-growth on sparse and dense data. |

## Results

**T10I4D100K (sparse):** at minimum support 50, my Apriori ran over 12× faster than PAMI's Apriori and about as fast as my ECLAT. Pattern counts matched PAMI at all 10 thresholds.

![Runtime vs minimum support](images/runtime.png)

**Bitmap Apriori vs PAMI FP-growth:**

| Dataset | Min. support | Patterns | Bitmap Apriori | PAMI FP-growth |
|---|---|---|---|---|
| T10I4D100K | 20 | 129,784 | 59.7 s, 1.7 GB | 18.7 s, 2.2 GB |
| Chess (dense) | 1400 | 3,455,604 | 38.0 s, 2.2 GB | 27.8 s, 1.9 GB |
| Chess (dense) | 850 | 71,767,202 | 902.6 s, 11.6 GB | Ran out of memory |

FP-growth is faster where it finishes; the bitmap version was able to complete the largest dense run. Times are from single Colab runs and memory is process RSS, so treat both as approximate.

## Running

Open a notebook in Google Colab and run the cells in order. They download the datasets and install PAMI. The Chess run at support 850 needs about 12 GB of RAM.
