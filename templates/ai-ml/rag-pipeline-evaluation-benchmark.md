# RAG pipeline & evaluation benchmark

Design a repeatable retrieval-and-generation benchmark with grounded metrics and error analysis.

## Prompt

```text
Design an evaluation benchmark for this Retrieval-Augmented Generation (RAG) system. Define representative use cases and a versioned dataset with queries, reference answers, relevant source IDs, and unanswerable cases. Specify retrieval metrics (such as Recall@k and MRR), context relevance/coverage, answer correctness, faithfulness/groundedness, citation accuracy, latency, and cost. Explain annotation guidance, human review, evaluator calibration, confidence intervals, regression thresholds, and slice analysis. Include adversarial and out-of-domain cases. Separate retrieval failures from generation failures and propose an experiment report template. Do not treat an LLM judge as ground truth.

RAG architecture and corpus:
[describe]

Users, risk level and target behavior:
[describe]
```
