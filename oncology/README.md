# Oncology benchmark records

The 2 × 2 experiment (Llama 3 8B or Mistral 7B, dense or hybrid retrieval) repeated on 200 oncology questions from `rag-mini-bioasq`, with breast cancer as a subgroup. Only the questions differ from the original run in the parent folder: same corpus, index, generators, judge (Qwen2.5 7B), retrieval depth, temperature, seed and hardware. Run on 12–13 December 2026.

The code is in [samueladole/MDATS79](https://github.com/samueladole/MDATS79), branch `feat/graph-retrieval`:

| Step | Code | Commit |
|---|---|---|
| Question selection and run | `data/loaders/bioasq.py` (`load_oncology_queries`), `experiments/run_2x2_factorial.py --benchmark oncology` | a4693fd |
| Rescoring | `experiments/rescore.py` | 009f560 |
| Breastfeeding relabelling | `data/loaders/bioasq.py` (`analysis_subgroup`) | a3128d3 |
| Analysis | `experiments/analyse_oncology.py` | 46f7795 |

## Files

| File | Contents |
|---|---|
| `oncology_benchmark.csv` | The run as recorded: 800 rows, 794 with complete scores. |
| `oncology_benchmark_rescored.csv` | The same rows with the six failed evaluations scored again by Qwen2.5 7B on the same passages, with a 600 s limit instead of 180 s. Three completed and three failed again (unparseable judge output), leaving 797 complete. **The reported results use this file.** |
| `oncology_benchmark_small_judge.csv` | All 800 answers scored again by the CPU profile's judges: Qwen2.5 1.5B (faithfulness, correctness) and Llama 3.2 3B (context relevance). Used only for judge agreement; 791 complete. |
| `oncology_retrieval_hits.csv` | Per question and retrieval strategy: relevant passages, how many are in the corpus, whether one is in the top five (hit@5), and the first such rank. |
| `contexts/<condition>/<query_id>.json` | The telemetry record of each answer as the run wrote it, including the retrieved chunk IDs. Passage text is truncated to 500 characters; the full text is in the corpus. |

In the rescored and small-judge files, the columns `judge_model`, `relevance_judge_model` and `rescored` record which judges scored each file and which rows were scored again. The `subgroup` column is `breast` or `oncology` as selected; eight `breast` questions concern breastfeeding and are reported separately in the analysis (`analysis_subgroup`).

Passage excerpts in `contexts/` come from `rag-mini-bioasq` ([rag-datasets/rag-mini-bioasq](https://huggingface.co/datasets/rag-datasets/rag-mini-bioasq), CC BY 2.5), derived from BioASQ Task 11b and PubMed abstracts.
