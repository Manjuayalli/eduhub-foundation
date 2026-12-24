# Hybrid retrieval

Specifies vector plus keyword search, a rank merge, and a repeatable scorecard beside the Assessment 2 baseline. The corpus and `match_knowledge` stay in `student-rag-corpus.md`. The baseline report stays in `docs/assessment-2/rag-evaluation.md`. The course tutor and the learning assistant call this search after the score script uses it.

This feature adds `public.search_knowledge_text` in `supabase/migrations/20261125120000_hybrid_knowledge_search.sql`. It adds no table and no column. It does not replace `match_knowledge`.

## Search

`search_knowledge_text` is `security invoker`. The existing `rag_chunks` select policy still applies. The function reads `title` and `body` with English full text. A blank query returns no rows. It returns at most 10 rows.

The shared merge is `fuseChunks` in `supabase/functions/_shared/hybrid-search.ts`.

1. Take up to 10 vector rows from `match_knowledge` and up to 10 text rows from `search_knowledge_text`.
2. Give each row `1 / (60 + rank)`. Rank starts at 1. A row in both lists keeps both scores.
3. A row in both lists that also contains a query word of 3 or more characters gets `0.02` for each shared word, at most 5 words.
4. Sort by that score, then by id.

The keyword query sent to the text function is those words joined by `or`, at most 8 words. A text-search error leaves the vector list in place. A vector error stops the search.

The course tutor filters the merged rows to this course’s chunks and FAQ chunks. Catalogue search keeps the merged list. Both then call `rerankWithGemini` in `supabase/functions/_shared/hybrid-judge.ts`: one `gemini-3.5-flash-lite` call, temperature 0, returns ids in relevance order. A 503 or a high-demand reply is tried once more, then on `gemini-3.1-flash-lite`. On 20 December 2026 `gemini-2.5-flash` returned 404 for this key, and `gemini-3.5-flash-lite` returned 503. A chunk the model omits stays after those ids, in merge order. A response that is not JSON fails the search with “The AI request failed.” Each caller then keeps 5. The follow-up is `student-review-follow-up.md`.

## Scores

`scripts/hybrid-rag-evaluation.ts` uses the same 90 queries as `scripts/fixtures/rag-queries.json`. It embeds them with `gemini-embedding-001`, calls both search functions as a student, and writes `docs/assessment-4/hybrid-rag.md`. It does not overwrite the Assessment 2 report. After each query it appends that query’s scores to `docs/assessment-4/hybrid-rag-progress.json`. A later run skips a query already in that file. The Markdown and `hybrid-rag.json` are written only when all 90 queries are scored. A quota stop keeps the progress file and does not write the report. The 24 December 2026 run scored all 90 queries. Noisy re-ranked Hit@5 is 0.967. Noisy vector Hit@5 on that same run is 1.000.

Hit@5 and MRR@5 use the same definitions as `student-rag-evaluation.md`, once for the vector list, once for the merged list, and once for the re-ranked list.

Context precision and answer relevance stay lexical. Faithfulness in the report is a Gemini judge of an answer written from the re-ranked top 5. The script also writes `docs/assessment-4/hybrid-rag.json`. The lexical helpers below stay for the unit tests.

| Score             | Definition                                                                                                                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Context precision | For a query with an expected key, the average of `relevant so far / rank` at each relevant row in the top 5. A query with no expected key is left out.                                        |
| Faithfulness      | The re-ranked report scores 1 when the Gemini judge returns `supported` and 0 when it returns `unsupported`. The All-row figure is the mean. The lexical word-copy helper is not that column. |
| Answer relevance  | The share of query words of 4 or more characters that also appear in the answer. On the re-ranked list the answer is the model’s answer.                                                      |

The comparison the review asked to move is noisy Hit@5: the re-ranked list must beat the vector list on the same run.

## Out of scope

- A cross-encoder package. The Gemini re-ranker and the stored `gemini-embedding-001` vectors are the follow-up above.
- Changing the stored 768-dimension vectors.
- The judged faithfulness cutoff. That waits for the first judged run. The noisy Hit@5 bar is in `student-eval-gate.md`.
