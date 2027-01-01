# RAGenius X

A retrieval-augmented generation system that checks its own answers against the retrieved text, plus an honest benchmark of how much each extra layer of complexity actually buys.

**Author:** Abdelrahman Mohamed Elsayed
**Try the verifier in your browser:** [https://abdelrahmanmo-1.github.io/ragenius-x/](https://abdelrahmanmo-1.github.io/ragenius-x/)

![Held-out results](assets/results.png)

## Pipeline

```mermaid
flowchart LR
  Q[Question] --> P[Plan and decompose]
  P --> R[BM25 + dense retrieval<br/>rank fusion]
  R --> K[Cross-encoder reranker]
  K --> J{Enough evidence?}
  J -- no, rewrite --> R
  J --> G[LLM answer with citations]
  G --> V{NLI check per sentence}
  V -- supported --> A[Answer]
  V -- not supported --> X[Refuse or retry]
```

The diagram shows the agentic path. The simpler baselines skip planning and the retry loop.

| Component | Model |
|---|---|
| Embeddings | `intfloat/multilingual-e5-small` |
| Reranker | `BAAI/bge-reranker-v2-m3` |
| Generator | `Qwen/Qwen2.5-3B-Instruct` |
| Verifier | `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` |

## Results on held-out data

180 questions from SQuAD 2.0, drawn from 8 articles not used by earlier splits: 120 answerable and 60 unanswerable.

| System | Correct (of 120) | Correctly refused (of 60) | Mean latency |
|---|---|---|---|
| Hybrid | 54.2% | 61.7% | 5.0 s |
| Hybrid + reranker | 63.3% | 48.3% | 5.6 s |
| Agentic | 58.3% | 63.3% | 11.4 s |
| Multi-agent (original) | 15.8% | 91.7% | 10.2 s |
| Multi-agent v2 | 64.2% | 55.0% | 17.2 s |

Paired comparisons on correctness:

* Multi-agent v2 vs original: +48 points (95% CI 39 to 58).
* Agentic vs hybrid: +4 points (95% CI -5 to 13). No demonstrated gain.
* Reranker vs hybrid: +9 points (exact p = 0.04). This comparison was not planned in advance, so treat it as exploratory.
* Multi-agent v2 vs reranker: +1 point. No demonstrated gain, at about three times the latency.

## What failed, and what I learned

* **The first multi-agent design answered very little.** Its critic could discard supported claims, one failed sub-task sank the whole answer, and sub-questions could lose their topic. Version 2 keeps the topic, drops the hard critic and falls back to the agentic loop. Much of its gain comes from that fallback.
* **Echoed question wording hurt verification.** The model repeated "In the context of ..." inside claims, and those claims passed the NLI check less often.
* **A development result did not hold.** On two-part questions, agentic beat hybrid 80% to 50% on 10 development questions. On 30 held-out ones it was 37% to 33%.
* **An adaptive router was dropped.** On the development set it answered 15 of 20 unanswerable questions.

## Limitations

* The system still answers many unanswerable questions. Evidence for a sentence does not mean the sentence answers the question.
* Correctness uses normalised string matching, which can miss valid paraphrases.
* Two-part questions are two single questions joined together, not true multi-hop reasoning.
* Arabic components exist but were not benchmarked.
* The browser demo covers verification only.

## Next step

Add an answerability check after verification, and evaluate it on a new held-out set.

## Reproduce

Open the notebook on a GPU, set `EVAL_SPLIT = "holdout"`, run the setup cells, then the evaluation cell.
