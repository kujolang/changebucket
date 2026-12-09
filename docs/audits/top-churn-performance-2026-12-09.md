# Top-churn ranking performance

Top-churn selection now calculates each file's churn once and swaps the cached scores alongside the files. Selection and tie ordering stay the same. The ranking uses an additional array with one score per input file.

The repository's top-churn benchmark ran three ranking calls per sample under Kujo 1.10.0 on Intel macOS. Three alternating baseline and candidate samples gave a median of 273.01 ms before and 170.99 ms after, a 37.4% reduction. Every sample produced the same SHA-256 hash of the ranked output. The measurement covers ranking time and excludes fixture preparation. Memory use was not measured.

The full verify script passed on both revisions, including 132 Kujo tests, 21 Python tests, a clean package and launcher smoke test, and the source artifact guard.

Baseline 9d42bc806bd22f06afb121e0beb310c8306fa056. Implementation 604ec8a02744f4b65c6e6eb1daeb65417a1fa582.
