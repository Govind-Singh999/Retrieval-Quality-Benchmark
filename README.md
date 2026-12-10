# Retrieval Quality Benchmark | RAG Evaluation Metrics

GOVIND AI LABS — independent AI-assisted Python implementation for evaluating document retrieval systems against explicit binary relevance judgments. No upstream implementation, dataset, model, credential or private project material is bundled.

## Run

Python 3.10+, standard library only.

```sh
python -m unittest discover -s tests -v
python retrieval_eval.py examples/synthetic.json --k 2
```

Input is a JSON list of cases, each with a unique `query_id`, ordered `ranked_ids` and binary `relevant_ids`. Duplicate IDs are rejected. Precision divides by k even when fewer than k results are returned. Recall, reciprocal rank and binary nDCG are macro-averaged across answerable cases. Cases with no relevant IDs are evaluated separately for empty-result abstention. Undefined macro metrics are null. The synthetic fixture is not a production benchmark. The utility does not implement a retriever, evaluate factual truth, or claim human relevance labels are comprehensive.

## Research references and attribution

- [FAISS](https://github.com/facebookresearch/faiss): upstream MIT license inspected; retrieval ecosystem reference only.
- [Sentence Transformers](https://github.com/huggingface/sentence-transformers): upstream Apache-2.0 license inspected; embedding/retrieval ecosystem reference only.
- [Qdrant](https://github.com/qdrant/qdrant): upstream Apache-2.0 license inspected; retrieval ecosystem reference only.

These projects are separately maintained, and their code, weights and data are not included or relicensed. No affiliation is claimed. The license for this independent implementation is MIT, as authorized by the repository owner. CI is configured, not yet run on GitHub. Use authorized data only.

Maintained by GOVIND AI LABS (Govind Singh Kushwah), with AI-assisted development.


## Discoverability

Evaluate ranked retrieval results with Precision@K, Recall@K, MRR, binary nDCG and abstention metrics using explicit relevance judgments and synthetic fixtures.

Topics: rag, information-retrieval, evaluation, python, rag-evaluation, ndcg, precision-recall, search-quality, llm-evaluation, govind-ai-labs, open-source.

Original contribution: MIT (see LICENSE). Upstream licenses and attribution remain unchanged.
