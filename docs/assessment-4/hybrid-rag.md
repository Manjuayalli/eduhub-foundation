# Hybrid retrieval

Same 90 queries as `docs/assessment-2/rag-evaluation.md`. Vector is the first 5 rows from `match_knowledge`. Hybrid is the first 5 rows after the rank merge with `search_knowledge_text`. Re-ranked is the first 5 rows after one Gemini call orders that merged list. The call uses `gemini-3.5-flash-lite`, and `gemini-3.1-flash-lite` when that model is busy.

Judged faithfulness is a Gemini answer written from the re-ranked notes, then a second call that marks the answer supported or unsupported. The figure is the mean of those scores. Context precision stays the average precision of the expected key inside the top 5. The build does not fail on this file.

| Set      | Queries | Vector Hit@5 | Hybrid Hit@5 | Re-ranked Hit@5 | Vector MRR@5 | Hybrid MRR@5 | Re-ranked MRR@5 | Vector precision | Hybrid precision | Re-ranked precision | Judged faithfulness | Vector relevance | Hybrid relevance | Re-ranked relevance |
| -------- | ------: | -----------: | -----------: | --------------: | -----------: | -----------: | --------------: | ---------------: | ---------------: | ------------------: | ------------------: | ---------------: | ---------------: | ------------------: |
| Matching |      30 |        1.000 |        0.867 |           1.000 |        0.967 |        0.356 |           1.000 |            0.967 |            0.356 |               1.000 |               1.000 |            0.650 |            0.497 |               0.563 |
| Noisy    |      30 |        1.000 |        0.900 |           0.967 |        0.940 |        0.429 |           0.967 |            0.940 |            0.429 |               0.967 |               1.000 |            0.437 |            0.381 |               0.357 |
| Extreme  |      30 |        0.600 |        0.333 |           0.333 |        0.407 |        0.097 |           0.161 |            0.407 |            0.097 |               0.161 |               1.000 |            0.527 |            0.557 |               0.908 |
| All      |      90 |        0.920 |        0.773 |           0.853 |        0.844 |        0.334 |           0.819 |            0.844 |            0.334 |               0.819 |               1.000 |            0.538 |            0.478 |               0.609 |
