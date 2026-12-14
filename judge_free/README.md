# Checks that involve no judge

Labels that test the RAGAS judge (Qwen2.5 7B) against something other than itself, for the original benchmark (`../benchmark_20260813_033105.csv`) and the oncology benchmark (`../oncology/oncology_benchmark_rescored.csv`). They answer a publication review that questioned scoring the risk score and correctness with the same judge.

The code is `experiments/analyse_revision.py` in [samueladole/MDATS79](https://github.com/samueladole/MDATS79), branch `feat/graph-retrieval`, commit 4d17f4f.

## Files

| File | Contents |
|---|---|
| `original_judge_free.csv` | One row per record of the original benchmark (800). |
| `oncology_judge_free.csv` | One row per record of the oncology benchmark (800). |
| `original_retrieval_hits.csv` | Per question and retrieval strategy (400 rows): relevant passages, how many are in the corpus, whether one is in the top five (hit@5), and the first such rank. The original run did not store its retrieved chunks, so retrieval was run again with the same index and settings; such a re-run reproduces the published top five for 199 or 200 of the 200 questions. The oncology equivalent is `../oncology/oncology_retrieval_hits.csv`. |

Rows join to the benchmark files on `query_id`, `llm_model` and `retrieval_strategy`.

## Columns of the judge-free files

| Column | Meaning |
|---|---|
| `check` | `yesno` if the reference opens with "Yes" or "No"; `factoid` if the reference has six words or fewer and is not yes/no; empty otherwise (not checkable). |
| `polarity` | For `yesno` rows: the answer opens with `yes` or `no`, states that the passages lack the information (`abstain`), or does neither (`unclear`). |
| `jf_correct` | 1 or 0. For `yesno` rows, whether the answer's Yes or No matches the reference's; empty for `abstain` and `unclear`. For `factoid` rows, whether every reference word, function words aside, appears in the answer. |
| `jf_recall` | For `factoid` rows, the share of reference words (function words aside) that appear in the answer. |
| `abstained` | Whether the answer's first 250 characters state that the passages do not contain the information or that the question cannot be answered, and it does not open with "Yes" or "No". Defined for every row. |

On the original benchmark, 215 records have a `jf_correct` value (111 yes/no, 104 factoid); on the oncology benchmark, 138 (126 yes/no, 12 factoid).

Answers and references are not repeated here; they are in the benchmark files.
