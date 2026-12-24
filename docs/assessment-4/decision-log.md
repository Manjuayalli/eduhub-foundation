# Assessment 4 decision log

Live app: [https://eduhub-foundation.vercel.app/](https://eduhub-foundation.vercel.app/). Repository: [manju55980/eduhub-foundation](https://github.com/manju55980/eduhub-foundation). The four-minute demo is [demo.md](demo.md). Role passwords stay out of this repository.

## Done

- The course tutor is one supervisor, `ai-tutor`, over a planner, a retriever, and a grader. One live trace is in [tutor-trace.md](tutor-trace.md). Confidence below 0.70, or a verdict with no citation, is refused.
- Catalogue search and the tutor merge vector rows with English full-text rows, then one Gemini call re-ranks that list. Query embeddings use `gemini-embedding-001`. On 20 December 2026 the seed replaced the stored vectors with that same model: 5,000 FAQ rows and 64 catalogue rows. `ai-agent` and `ai-tutor` were not redeployed after that write.
- Gemini and Ollama `llama3.2` each score macro F1 1.000 on all 40 held-out rows. A supported answer makes the next tutor question harder. A partial or unsupported answer makes it easier.
- `completion-webhook` checks a Svix signature, upserts one HubSpot contact per completed enrollment, and tries a failed write again. A second delivery does not call HubSpot. The owner reports that this function is deployed. This log did not repeat a live completion call.
- GitHub Actions runs lint, the tests, `scripts/eval-gate.ts`, and the production build. It does not install Ollama. A missing hybrid run does not fail the build. Macro F1 still comes from the saved level comparison, cutoff 0.80. [CI run 9](https://github.com/manju55980/eduhub-foundation/actions/runs/45598494854) read the saved Markdown.

## Cut

- No fine-tuned model. The classifier is the existing Gemini and Ollama comparison, and it does not write `courses.level`.
- Context precision, and answer relevance on the vector and merge lists, still copy words from the retrieved text. Faithfulness in the 24 December 2026 report is the Gemini judge, and the All-row figure is 1.000.
- The 24 December 2026 run scored All-row re-ranked Hit@5 0.853 against vector 0.920. Noisy re-ranked Hit@5 is 0.967 and noisy vector Hit@5 is 1.000. Judged faithfulness is 1.000. The re-ranked list beat the rank merge and did not beat the vector list.
- The course title is not sent to HubSpot. The contact lifecycle is set to `customer`. No custom property was created.
- `resend-webhook` still records opened and failed mail only.

## Reflect

The strongest piece is the saved tutor trace together with a gate that fails when the re-ranked noisy list does not beat the vector list. The stored notes now use `gemini-embedding-001`. The live functions still need a redeploy before a production query uses that same model.
