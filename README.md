# Hybrid Retrieval for Agentic RAG in the Enterprise: A Survey of Fusion, Routing, Access Control and Evaluation

Companion repository for the survey *Hybrid Retrieval for Agentic RAG in the Enterprise: A Survey of Fusion, Routing, Access Control and Evaluation* by Dr Bibin Wilson (2026). It holds the paper list, every table of the survey in machine-readable form, the figures and the search queries.

## Contents

- [Paper list](#paper-list): all 154 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (peer-reviewed, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF and PNG).
- `search/`: the keyword queries behind the literature collection and `search_counts.py`, which counts matching records on arXiv and OpenAlex.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Related surveys and how this one differs. | 16 |
| [table-2](tables/table-2.csv) | Table 2. The six axes and their categories. | 6 |
| [table-3](tables/table-3.csv) | Table 3. Representative systems classified by the taxonomy (S = sparse, D = dense, LI = late interaction, G = graph, H = hierarchical summaries, St = structured, W = web search; KG = knowledge graph, DB = database). Columns cover axes A1 to A4; of A5, only row 38 addresses permissions and row 17 touches freshness, and A6 applies to evaluations rather than to systems. | 38 |
| [table-4](tables/table-4.csv) | Table 4. Modality profile (qualitative synthesis of [18], [20], [24], [34], [38], [42], [45], [46], [120]). | 6 |
| [table-5](tables/table-5.csv) | Table 5. Fusion and reranking methods. | 9 |
| [table-6](tables/table-6.csv) | Table 6. Routing approaches. | 9 |
| [table-7](tables/table-7.csv) | Table 7. Agentic control paradigms. | 6 |
| [table-8](tables/table-8.csv) | Table 8. Structured retrieval benchmarks and headline difficulty (as reported, not re-run). | 5 |
| [table-9](tables/table-9.csv) | Table 9. Enterprise threat model for hybrid agentic RAG. | 8 |
| [table-10](tables/table-10.csv) | Table 10. Benchmarks relevant to hybrid agentic enterprise RAG. Years follow the reference list (venue year for published work, arXiv year for preprints). | 16 |
| [table-11](tables/table-11.csv) | Table 11. FACETS: facets, metrics and minimum reporting. | 6 |
| [table-12](tables/table-12.csv) | Table 12. FACETS coverage of twelve representative evaluations in eleven rows (PoisonedRAG and SafeRAG share a row; our coding of the results as cited in this survey, by one coder; Yes = reported at the level FACETS asks, Partial = some of the facet's metrics, No = not reported). | 11 |
| [table-13](tables/table-13.csv) | Table 13. First-stage retrieval and fusion (as reported, not re-run). | 9 |
| [table-14](tables/table-14.csv) | Table 14. Hybrid and agentic multi-hop QA (as reported, not re-run). EM / F1 averaged over each paper's benchmark set. | 9 |
| [table-15](tables/table-15.csv) | Table 15. End-to-end, enterprise-style and stress results (as reported, not re-run). | 11 |
| [table-16](tables/table-16.csv) | Table 16. Default retrieval mix by query and data type. | 11 |
| [table-17](tables/table-17.csv) | Table 17. Reference architecture components mapped to FACETS. | 8 |

## Reproducing the search counts

```
python3 search/search_counts.py search/queries.json --since 2021-01-01 --until 2026-12-16
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

```
@misc{wilson2026hybrid,
  title  = {{Hybrid Retrieval for Agentic RAG in the Enterprise: A Survey of Fusion, Routing, Access Control and Evaluation}},
  author = {Bibin Wilson},
  year   = {2026},
  url    = {https://github.com/bibinwils/awesome-hybrid-agentic-rag}
}
```

## Paper list

### 2026

- [5] S. Mishra, S. Niroula, U. Yadav, D. Thakur, S. Gyawali, S. Gaire, "SoK: Agentic retrieval-augmented generation (RAG): Taxonomy, architectures, evaluation, and research directions," arXiv:2603.07379, 2026. [arXiv](https://arxiv.org/abs/2603.07379)
- [6] C. Tang, H. Li, Y. Li, et al., "Retrieval-augmented generation in the agentic era: Tradition, present, and prospect," arXiv:2611.30181, 2026. [arXiv](https://arxiv.org/abs/2611.30181)
- [9] A. Kamat, M. C. Mayer, M. Fedeli, et al., "A comprehensive survey of retrieval-augmented generation: From foundations to frontiers," Preprints.org 202611.1771 (v1), 2026 (not peer-reviewed). DOI:10.20944/preprints202611.1771.v1. [DOI](https://doi.org/10.20944/preprints202611.1771.v1)
- [10] A. A. Kamalipour, S. Asadi, M. M. Amiri Chimeh, "From vectors to knowledge graphs: A comprehensive analysis of modern retrieval-augmented generation architectures," Computer Science Review, vol. 61, 100925, 2026.
- [11] D. Wampler, D. Nielson, A. Seddighi, "Engineering the RAG stack: A comprehensive review of the architecture and trust frameworks for retrieval-augmented generation systems," arXiv:2601.05264, 2026. [arXiv](https://arxiv.org/abs/2601.05264)
- [12] Y. Mu, H. Hu, F. Li, et al., "Towards secure retrieval-augmented generation: A comprehensive review of threats, defenses and benchmarks," arXiv:2603.21654, 2026. [arXiv](https://arxiv.org/abs/2603.21654)
- [46] Z. Xiang, C. Wu, Q. Zhang, et al., "When to use graphs in RAG: A comprehensive analysis for graph retrieval-augmented generation (GraphRAG-Bench)," ICLR, 2026. arXiv:2506.05690. [arXiv](https://arxiv.org/abs/2506.05690)
- [53] M. Wang, B. Tan, Y. Gao, et al., "Balancing the blend: An experimental analysis of trade-offs in hybrid search," PVLDB, vol. 19, 2026. arXiv:2508.01405. [arXiv](https://arxiv.org/abs/2508.01405)
- [54] A. Chauhan, A. Agarwal, "The fusion tax: A diagnostic analysis of when hybrid retrieval hurts," IEEE Access, vol. 14, pp. 159620-159637, 2026. DOI:10.1109/ACCESS.2026.3743502. arXiv:2610.30612. [arXiv](https://arxiv.org/abs/2610.30612) · [DOI](https://doi.org/10.1109/ACCESS.2026.3743502)
- [77] Z. Wang, X. Zhu, S. Lin, H. Xue, M. Guo, Y. Zhang, "RAGRouter-Bench: A dataset and benchmark for adaptive RAG routing," arXiv:2602.00296, 2026. [arXiv](https://arxiv.org/abs/2602.00296)
- [79] Y. Guo, M. Su, S. Guan, L. Bai, Z. Hou, Z. Li, et al., "R2Adapter: A routing and rewriting adapter for efficient hybrid RAG," arXiv:2609.02894, 2026. [arXiv](https://arxiv.org/abs/2609.02894)
- [80] A.-L. Bornea, F. Ayed, A. De Domenico, N. Piovesan, T. Si Salem, A. Maatouk, "Telco-oRAG: Optimizing retrieval-augmented generation for telecom queries via hybrid retrieval and neural routing," IEEE Journal on Selected Areas in Communications, vol. 44, pp. 2334-2347, 2026. DOI:10.1109/JSAC.2025.3641573. arXiv:2505.11856. [arXiv](https://arxiv.org/abs/2505.11856) · [DOI](https://doi.org/10.1109/JSAC.2025.3641573)
- [139] Z. Chen, X. Ma, S. Zhuang, et al., "BrowseComp-Plus: A fair and disentangled evaluation benchmark for deep search agents," ACL (Long Papers), 2026. arXiv:2508.06600 (preprint title: "BrowseComp-Plus: A more fair and transparent evaluation benchmark of deep-research agent"). [arXiv](https://arxiv.org/abs/2508.06600)
- [147] J. Deng, J. Huang, Z. H. Wong, H. Liang, Q. Xu, B. Cui, W. Zhang, "Data-centric perspectives on agentic retrieval-augmented generation: A survey," Findings of ACL, 2026, pp. 1570-1588. DOI:10.18653/v1/2026.findings-acl.78. [DOI](https://doi.org/10.18653/v1/2026.findings-acl.78)
- [150] P. Jain, S. S. Nair, R. Goru, P. Agarwal, A. Yadav, Y. S. V. Varadharajan, C. Caramanis, "Succeeding at scale: Enterprise retrieval benchmark construction and index-preserving query adaptation for multi-tenant search," ICML Workshop on Connecting Low-rank Representations in AI, 2026. arXiv:2601.04646. [arXiv](https://arxiv.org/abs/2601.04646)
- [151] T. Chowdhury, "A survey of query routing between semantic and knowledge-graph retrieval for retrieval-augmented generation," Preprints.org 202611.2078 (v2), 2026 (not peer-reviewed). DOI:10.20944/preprints202611.2078.v2. [DOI](https://doi.org/10.20944/preprints202611.2078.v2)
- [152] M. Sunil, Shravya V, S. Venkatraman, J. Dhanith P R, "Rethinking knowledge retrieval for generation: A survey on RAG architectures and applications," arXiv:2610.01936, 2026. [arXiv](https://arxiv.org/abs/2610.01936)
- [153] S. Nandi, M. Shreya, K. Aatre, A. Sinha, P. Nischitha, "Retrieval-augmented generation (RAG): A comprehensive survey of architectures, optimization strategies, and open challenges," Discover Artificial Intelligence, vol. 6, art. 2047, 2026. DOI:10.1007/s44163-026-02859-9. [DOI](https://doi.org/10.1007/s44163-026-02859-9)
- [154] C. Zhou, Q. Zhang, "Rethinking access control for AI agents: Recent advances and open challenges," arXiv:2611.06764, 2026. [arXiv](https://arxiv.org/abs/2611.06764)

### 2025

- [3] A. Singh, A. Ehtesham, S. Kumar, T. Talaei Khoei, "Agentic retrieval-augmented generation: A survey on agentic RAG," arXiv:2501.09136, 2025. [arXiv](https://arxiv.org/abs/2501.09136)
- [4] Y. Li, W. Zhang, Y. Yang, et al., "Towards agentic RAG with deep reasoning: A survey of RAG-reasoning systems in LLMs," arXiv:2507.09477, 2025. [arXiv](https://arxiv.org/abs/2507.09477)
- [8] H. Han, Y. Wang, H. Shomer, et al., "Retrieval-augmented generation with graphs (GraphRAG)," arXiv:2501.00309, 2025. [arXiv](https://arxiv.org/abs/2501.00309)
- [36] M. Faysse, H. Sibille, T. Wu, et al., "ColPali: Efficient document retrieval with vision language models," ICLR, 2025. arXiv:2407.01449. [arXiv](https://arxiv.org/abs/2407.01449)
- [39] Z. Guo, L. Xia, Y. Yu, T. Ao, C. Huang, "LightRAG: Simple and fast retrieval-augmented generation," Findings of EMNLP, 2025. arXiv:2410.05779. [arXiv](https://arxiv.org/abs/2410.05779)
- [41] B. Jimenez Gutierrez, Y. Shu, W. Qi, S. Zhou, Y. Su, "From RAG to memory: Non-parametric continual learning for large language models (HippoRAG 2)," ICML, 2025. arXiv:2502.14802. [arXiv](https://arxiv.org/abs/2502.14802)
- [45] H. Han, L. Ma, Y. Wang, et al., "RAG vs. GraphRAG: A systematic evaluation and key insights," arXiv:2502.11371, 2025. [arXiv](https://arxiv.org/abs/2502.11371)
- [47] B. Chen, Z. Guo, Z. Yang, et al., "PathRAG: Pruning graph-based retrieval augmented generation with relational paths," arXiv:2502.14902, 2025. [arXiv](https://arxiv.org/abs/2502.14902)
- [64] O. Weller, K. Ricci, E. Yang, A. Yates, D. Lawrie, B. Van Durme, "Rank1: Test-time compute for reranking in information retrieval," COLM, 2025. arXiv:2502.18418. [arXiv](https://arxiv.org/abs/2502.18418)
- [65] R. Shao, R. Qiao, V. Kishore, et al., "ReasonIR: Training retrievers for reasoning tasks," arXiv:2504.20595, 2025. [arXiv](https://arxiv.org/abs/2504.20595)
- [76] F. Mu, L. Zhang, Y. Jiang, et al., "Unsupervised query routing for retrieval augmented generation," arXiv:2501.07793, 2025. [arXiv](https://arxiv.org/abs/2501.07793)
- [78] Y. Guo, M. Su, S. Guan, Z. Sun, X. Jin, J. Guo, X. Cheng, "RouteRAG: Efficient retrieval-augmented generation from text and graph via reinforcement learning," arXiv:2512.09487, 2025. [arXiv](https://arxiv.org/abs/2512.09487)
- [86] B. Jin, H. Zeng, Z. Yue, et al., "Search-R1: Training LLMs to reason and leverage search engines with reinforcement learning," arXiv:2503.09516, 2025. [arXiv](https://arxiv.org/abs/2503.09516)
- [87] H. Song, J. Jiang, Y. Min, et al., "R1-Searcher: Incentivizing the search capability in LLMs via reinforcement learning," arXiv:2503.05592, 2025. [arXiv](https://arxiv.org/abs/2503.05592)
- [88] M. Chen, T. Li, H. Sun, et al., "ReSearch: Learning to reason with search for LLMs via reinforcement learning," arXiv:2503.19470, 2025. [arXiv](https://arxiv.org/abs/2503.19470)
- [89] Y. Zheng, D. Fu, X. Hu, et al., "DeepResearcher: Scaling deep research via reinforcement learning in real-world environments," arXiv:2504.03160, 2025. [arXiv](https://arxiv.org/abs/2504.03160)
- [90] X. Li, G. Dong, J. Jin, et al., "Search-o1: Agentic search-enhanced large reasoning models," EMNLP, 2025. arXiv:2501.05366. [arXiv](https://arxiv.org/abs/2501.05366)
- [91] H. Sun, Z. Qiao, J. Guo, et al., "ZeroSearch: Incentivize the search capability of LLMs without searching," arXiv:2505.04588, 2025. [arXiv](https://arxiv.org/abs/2505.04588)
- [92] L. Wang, H. Chen, N. Yang, X. Huang, Z. Dou, F. Wei, "Chain-of-retrieval augmented generation (CoRAG)," NeurIPS, 2025. arXiv:2501.14342. [arXiv](https://arxiv.org/abs/2501.14342)
- [96] X. Li, J. Jin, G. Dong, et al., "WebThinker: Empowering large reasoning models with deep research capability," NeurIPS, 2025. arXiv:2504.21776. [arXiv](https://arxiv.org/abs/2504.21776)
- [98] F. Lei, J. Chen, Y. Ye, et al., "Spider 2.0: Evaluating language models on real-world enterprise text-to-SQL workflows," ICLR, 2025. arXiv:2411.07763. [arXiv](https://arxiv.org/abs/2411.07763)
- [108] S. S. Bhatt, T. Rajore, K. Aggarwal, et al., "Enterprise AI must enforce participant-aware access control," arXiv:2509.14608, 2025. [arXiv](https://arxiv.org/abs/2509.14608)
- [110] W. Zou, R. Geng, B. Wang, J. Jia, "PoisonedRAG: Knowledge corruption attacks to retrieval-augmented generation of large language models," USENIX Security, 2025. arXiv:2402.07867. [arXiv](https://arxiv.org/abs/2402.07867)
- [112] X. Liang, S. Niu, Z. Li, et al., "SafeRAG: Benchmarking security in retrieval-augmented generation of large language model," ACL, 2025. arXiv:2501.18636. [arXiv](https://arxiv.org/abs/2501.18636)
- [115] J. Ouyang, T. Pan, M. Cheng, R. Yan, Y. Luo, J. Lin, Q. Liu, "HoH: A dynamic benchmark for evaluating the impact of outdated information on retrieval-augmented generation," ACL, 2025, pp. 6036-6063. arXiv:2503.04800. [arXiv](https://arxiv.org/abs/2503.04800)
- [117] P. K. Choubey, X. Peng, S. Bhagavath, K.-H. Huang, C. Xiong, C.-S. Wu, "Benchmarking deep search over heterogeneous enterprise data (HERB)," EMNLP Industry Track, 2025, pp. 501-517. arXiv:2506.23139. [arXiv](https://arxiv.org/abs/2506.23139)
- [123] K. Enevoldsen, I. Chung, I. Kerboua, M. Kardos, et al., "MMTEB: Massive multilingual text embedding benchmark," ICLR, 2025. arXiv:2502.13595. [arXiv](https://arxiv.org/abs/2502.13595)
- [124] H. Su, H. Yen, M. Xia, et al., "BRIGHT: A realistic and challenging benchmark for reasoning-intensive retrieval," ICLR, 2025. arXiv:2407.12883. [arXiv](https://arxiv.org/abs/2407.12883)
- [135] S. Krishna, K. Krishna, A. Mohananey, et al., "Fact, fetch, and reason: A unified evaluation of retrieval-augmented generation (FRAMES)," NAACL, 2025. arXiv:2409.12941. [arXiv](https://arxiv.org/abs/2409.12941)
- [138] J. Wei, Z. Sun, S. Papay, et al., "BrowseComp: A simple yet challenging benchmark for browsing agents," arXiv:2504.12516, 2025. [arXiv](https://arxiv.org/abs/2504.12516)
- [140] R. Pradeep, N. Thakur, S. Sharifymoghaddam, et al., "Ragnarok: A reusable RAG framework and baselines for TREC 2024 retrieval-augmented generation track," ECIR, 2025. arXiv:2406.16828. [arXiv](https://arxiv.org/abs/2406.16828)
- [144] P. Jiang, S. Ouyang, Y. Jiao, M. Zhong, R. Tian, J. Han, "A survey on retrieval and structuring augmented generation with large language models," KDD, 2025. DOI:10.1145/3711896.3736557. arXiv:2509.10697. [arXiv](https://arxiv.org/abs/2509.10697) · [DOI](https://doi.org/10.1145/3711896.3736557)
- [145] Q. Zhang, S. Chen, Y. Bei, et al., "A survey of graph retrieval-augmented generation for customized large language models," arXiv:2501.13958, 2025. [arXiv](https://arxiv.org/abs/2501.13958)
- [146] Y. Xi, J. Lin, Y. Xiao, et al., "A survey of LLM-based deep search agents: Paradigm, optimization, evaluation, and challenges," arXiv:2508.05668, 2025. [arXiv](https://arxiv.org/abs/2508.05668)
- [148] C. Sharma, "Retrieval-augmented generation: A comprehensive survey of architectures, enhancements, and robustness frontiers," arXiv:2506.00054, 2025. [arXiv](https://arxiv.org/abs/2506.00054)

### 2024

- [7] B. Peng, Y. Zhu, Y. Liu, et al., "Graph retrieval-augmented generation: A survey," arXiv:2408.08921, 2024. [arXiv](https://arxiv.org/abs/2408.08921)
- [16] N. F. Liu, K. Lin, J. Hewitt, et al., "Lost in the middle: How language models use long contexts," TACL, 2024. arXiv:2307.03172. [arXiv](https://arxiv.org/abs/2307.03172)
- [17] Z. Li, C. Li, M. Zhang, Q. Mei, M. Bendersky, "Retrieval augmented generation or long-context LLMs? A comprehensive study and hybrid approach," EMNLP Industry Track, 2024. arXiv:2407.16833. [arXiv](https://arxiv.org/abs/2407.16833)
- [28] J. Chen, S. Xiao, P. Zhang, et al., "M3-Embedding (BGE M3): Multi-linguality, multi-functionality, multi-granularity text embeddings through self-knowledge distillation," Findings of ACL, 2024. arXiv:2402.03216. [arXiv](https://arxiv.org/abs/2402.03216)
- [37] L. Dhulipala, M. Hadian, R. Jayaram, J. Lee, V. Mirrokni, "MUVERA: Multi-vector retrieval via fixed dimensional encodings," NeurIPS, 2024. arXiv:2405.19504. [arXiv](https://arxiv.org/abs/2405.19504)
- [38] D. Edge, H. Trinh, N. Cheng, et al., "From local to global: A graph RAG approach to query-focused summarization," arXiv:2404.16130, 2024. [arXiv](https://arxiv.org/abs/2404.16130)
- [40] B. Jimenez Gutierrez, Y. Shu, Y. Gu, M. Yasunaga, Y. Su, "HippoRAG: Neurobiologically inspired long-term memory for large language models," NeurIPS, 2024. arXiv:2405.14831. [arXiv](https://arxiv.org/abs/2405.14831)
- [42] P. Sarthi, S. Abdullah, A. Tuli, S. Khanna, A. Goldie, C. D. Manning, "RAPTOR: Recursive abstractive processing for tree-organized retrieval," ICLR, 2024. arXiv:2401.18059. [arXiv](https://arxiv.org/abs/2401.18059)
- [43] X. He, Y. Tian, Y. Sun, et al., "G-Retriever: Retrieval-augmented generation for textual graph understanding and question answering," NeurIPS, 2024. arXiv:2402.07630. [arXiv](https://arxiv.org/abs/2402.07630)
- [44] J. Sun, C. Xu, L. Tang, et al., "Think-on-Graph: Deep and responsible reasoning of large language model on knowledge graph," ICLR, 2024. arXiv:2307.07697. [arXiv](https://arxiv.org/abs/2307.07697)
- [51] K. Sawarkar, A. Mangal, S. R. Solanki, "Blended RAG: Improving RAG accuracy with semantic search and hybrid query-based retrievers," IEEE MIPR, 2024. arXiv:2404.07220. [arXiv](https://arxiv.org/abs/2404.07220)
- [52] B. Sarmah, B. Hall, R. Rao, et al., "HybridRAG: Integrating knowledge graphs and vector retrieval augmented generation for efficient information extraction," ACM ICAIF, 2024. arXiv:2408.04948. [arXiv](https://arxiv.org/abs/2408.04948)
- [56] H. Zhang, J. Liu, Z. Zhu, S. Zeng, M. Sheng, T. Yang, G. Dai, Y. Wang, "Efficient and effective retrieval of dense-sparse hybrid vectors using graph-based approximate nearest neighbor search," arXiv:2410.20381, 2024. [arXiv](https://arxiv.org/abs/2410.20381)
- [57] Anthropic, "Introducing contextual retrieval," vendor technical report (engineering blog), 19 September 2024, <https://www.anthropic.com/news/contextual-retrieval>. Results are vendor-reported and not peer-reviewed.
- [58] Z. Rackauckas, "RAG-Fusion: A new take on retrieval-augmented generation," arXiv:2402.03367, 2024. [arXiv](https://arxiv.org/abs/2402.03367)
- [63] S. Zhuang, H. Zhuang, B. Koopman, G. Zuccon, "A setwise approach for effective and highly efficient zero-shot ranking with large language models," SIGIR, 2024. arXiv:2310.09497. [arXiv](https://arxiv.org/abs/2310.09497)
- [66] Z. Qin, R. Jagerman, K. Hui, et al., "Large language models are effective text rankers with pairwise ranking prompting," Findings of NAACL, 2024. arXiv:2306.17563. [arXiv](https://arxiv.org/abs/2306.17563)
- [70] A. Asai, Z. Wu, Y. Wang, A. Sil, H. Hajishirzi, "Self-RAG: Learning to retrieve, generate, and critique through self-reflection," ICLR, 2024. arXiv:2310.11511. [arXiv](https://arxiv.org/abs/2310.11511)
- [71] S.-Q. Yan, J.-C. Gu, Y. Zhu, Z.-H. Ling, "Corrective retrieval augmented generation," arXiv:2401.15884, 2024. [arXiv](https://arxiv.org/abs/2401.15884)
- [72] S. Jeong, J. Baek, S. Cho, S. J. Hwang, J. C. Park, "Adaptive-RAG: Learning to adapt retrieval-augmented large language models through question complexity," NAACL, 2024. arXiv:2403.14403. [arXiv](https://arxiv.org/abs/2403.14403)
- [74] W. Su, Y. Tang, Q. Ai, Z. Wu, Y. Liu, "DRAGIN: Dynamic retrieval augmented generation based on the real-time information needs of large language models," ACL, 2024. arXiv:2403.10081. [arXiv](https://arxiv.org/abs/2403.10081)
- [93] T. Zhang, S. G. Patil, N. Jain, et al., "RAFT: Adapting language model to domain specific RAG," COLM, 2024. arXiv:2403.10131. [arXiv](https://arxiv.org/abs/2403.10131)
- [95] O. Khattab, A. Singhvi, P. Maheshwari, et al., "DSPy: Compiling declarative language model calls into self-improving pipelines," ICLR, 2024. arXiv:2310.03714. [arXiv](https://arxiv.org/abs/2310.03714)
- [101] D. Gao, H. Wang, Y. Li, et al., "Text-to-SQL empowered by large language models: A benchmark evaluation (DAIL-SQL)," PVLDB, 2024. arXiv:2308.15363. [arXiv](https://arxiv.org/abs/2308.15363)
- [102] S. Talaei, M. Pourreza, Y.-C. Chang, A. Mirhoseini, A. Saberi, "CHESS: Contextual harnessing for efficient SQL synthesis," arXiv:2405.16755, 2024. [arXiv](https://arxiv.org/abs/2405.16755)
- [103] S.-A. Chen, L. Miculicich, J. M. Eisenschlos, et al., "TableRAG: Million-token table understanding with language models," NeurIPS, 2024. arXiv:2410.04739. [arXiv](https://arxiv.org/abs/2410.04739)
- [104] S. Wu, S. Zhao, M. Yasunaga, et al., "STaRK: Benchmarking LLM retrieval on textual and relational knowledge bases," NeurIPS Datasets and Benchmarks, 2024. arXiv:2404.13207. [arXiv](https://arxiv.org/abs/2404.13207)
- [109] R. Akkiraju, A. Xu, D. Bora, et al., "FACTS about building retrieval augmented generation-based chatbots," arXiv:2407.07858, 2024. [arXiv](https://arxiv.org/abs/2407.07858)
- [113] S. Zeng, J. Zhang, P. He, et al., "The good and the bad: Exploring privacy issues in retrieval-augmented generation (RAG)," Findings of ACL, 2024. arXiv:2402.16893. [arXiv](https://arxiv.org/abs/2402.16893)
- [114] J. Xue, M. Zheng, Y. Hu, et al., "BadRAG: Identifying vulnerabilities in retrieval augmented generation of large language models," arXiv:2406.00083, 2024. [arXiv](https://arxiv.org/abs/2406.00083)
- [116] T. Vu, M. Iyyer, X. Wang, et al., "FreshLLMs: Refreshing large language models with search engine augmentation," Findings of ACL, 2024. arXiv:2310.03214. [arXiv](https://arxiv.org/abs/2310.03214)
- [118] L. Patel, P. Kraft, C. Guestrin, M. Zaharia, "ACORN: Performant and predicate-agnostic search over vector embeddings and structured data," SIGMOD, 2024. arXiv:2403.04871. [arXiv](https://arxiv.org/abs/2403.04871)
- [130] S. Es, J. James, L. Espinosa-Anke, S. Schockaert, "RAGAS: Automated evaluation of retrieval augmented generation," EACL System Demonstrations, 2024. arXiv:2309.15217. [arXiv](https://arxiv.org/abs/2309.15217)
- [131] J. Saad-Falcon, O. Khattab, C. Potts, M. Zaharia, "ARES: An automated evaluation framework for retrieval-augmented generation systems," NAACL, 2024. arXiv:2311.09476. [arXiv](https://arxiv.org/abs/2311.09476)
- [132] J. Chen, H. Lin, X. Han, L. Sun, "Benchmarking large language models in retrieval-augmented generation (RGB)," AAAI, 2024. arXiv:2309.01431. [arXiv](https://arxiv.org/abs/2309.01431)
- [133] X. Yang, K. Sun, H. Xin, et al., "CRAG: Comprehensive RAG benchmark," NeurIPS Datasets and Benchmarks, 2024. arXiv:2406.04744. [arXiv](https://arxiv.org/abs/2406.04744)
- [134] Y. Tang, Y. Yang, "MultiHop-RAG: Benchmarking retrieval-augmented generation for multi-hop queries," COLM, 2024. arXiv:2401.15391. [arXiv](https://arxiv.org/abs/2401.15391)
- [136] A. Salemi, H. Zamani, "Evaluating retrieval quality in retrieval-augmented generation (eRAG)," SIGIR, 2024. arXiv:2404.13781. [arXiv](https://arxiv.org/abs/2404.13781)
- [137] D. Ru, L. Qiu, X. Hu, et al., "RAGChecker: A fine-grained framework for diagnosing retrieval-augmented generation," NeurIPS Datasets and Benchmarks, 2024. arXiv:2408.08067. [arXiv](https://arxiv.org/abs/2408.08067)
- [149] X. Wang, Z. Wang, X. Gao, et al., "Searching for best practices in retrieval-augmented generation," EMNLP, 2024, pp. 17716-17736. arXiv:2407.01219. [arXiv](https://arxiv.org/abs/2407.01219)

### 2023

- [2] Y. Gao, Y. Xiong, X. Gao, et al., "Retrieval-augmented generation for large language models: A survey," arXiv:2312.10997, 2023. [arXiv](https://arxiv.org/abs/2312.10997)
- [15] G. Izacard, P. Lewis, M. Lomeli, et al., "Atlas: Few-shot learning with retrieval augmented language models," JMLR, 2023. arXiv:2208.03299. [arXiv](https://arxiv.org/abs/2208.03299)
- [49] S. Bruch, S. Gai, A. Ingber, "An analysis of fusion functions for hybrid retrieval," ACM Transactions on Information Systems, 2023. arXiv:2210.11934. [arXiv](https://arxiv.org/abs/2210.11934)
- [55] H. Kulkarni, S. MacAvaney, N. Goharian, O. Frieder, "Lexically-accelerated dense retrieval," SIGIR, 2023. DOI:10.1145/3539618.3591715. arXiv:2307.16779. [arXiv](https://arxiv.org/abs/2307.16779) · [DOI](https://doi.org/10.1145/3539618.3591715)
- [61] W. Sun, L. Yan, X. Ma, et al., "Is ChatGPT good at search? Investigating large language models as re-ranking agents (RankGPT)," EMNLP, 2023. arXiv:2304.09542. [arXiv](https://arxiv.org/abs/2304.09542)
- [62] R. Pradeep, S. Sharifymoghaddam, J. Lin, "RankZephyr: Effective and robust zero-shot listwise reranking is a breeze!," arXiv:2312.02724, 2023. [arXiv](https://arxiv.org/abs/2312.02724)
- [67] L. Gao, X. Ma, J. Lin, J. Callan, "Precise zero-shot dense retrieval without relevance labels (HyDE)," ACL, 2023. arXiv:2212.10496. [arXiv](https://arxiv.org/abs/2212.10496)
- [68] L. Wang, N. Yang, F. Wei, "Query2doc: Query expansion with large language models," EMNLP, 2023. arXiv:2303.07678. [arXiv](https://arxiv.org/abs/2303.07678)
- [69] X. Ma, Y. Gong, P. He, H. Zhao, N. Duan, "Query rewriting for retrieval-augmented large language models," EMNLP, 2023. arXiv:2305.14283. [arXiv](https://arxiv.org/abs/2305.14283)
- [73] Z. Jiang, F. F. Xu, L. Gao, et al., "Active retrieval augmented generation (FLARE)," EMNLP, 2023. arXiv:2305.06983. [arXiv](https://arxiv.org/abs/2305.06983)
- [75] A. Mallen, A. Asai, V. Zhong, R. Das, D. Khashabi, H. Hajishirzi, "When not to trust language models: Investigating effectiveness of parametric and non-parametric memories," ACL, 2023. arXiv:2212.10511. [arXiv](https://arxiv.org/abs/2212.10511)
- [81] O. Press, M. Zhang, S. Min, L. Schmidt, N. A. Smith, M. Lewis, "Measuring and narrowing the compositionality gap in language models (Self-Ask)," Findings of EMNLP, 2023. arXiv:2210.03350. [arXiv](https://arxiv.org/abs/2210.03350)
- [82] S. Yao, J. Zhao, D. Yu, et al., "ReAct: Synergizing reasoning and acting in language models," ICLR, 2023. arXiv:2210.03629. [arXiv](https://arxiv.org/abs/2210.03629)
- [83] H. Trivedi, N. Balasubramanian, T. Khot, A. Sabharwal, "Interleaving retrieval with chain-of-thought reasoning for knowledge-intensive multi-step questions (IRCoT)," ACL, 2023. arXiv:2212.10509. [arXiv](https://arxiv.org/abs/2212.10509)
- [84] T. Schick, J. Dwivedi-Yu, R. Dessi, et al., "Toolformer: Language models can teach themselves to use tools," NeurIPS, 2023. arXiv:2302.04761. [arXiv](https://arxiv.org/abs/2302.04761)
- [94] Z. Shao, Y. Gong, Y. Shen, et al., "Enhancing retrieval-augmented large language models with iterative retrieval-generation synergy (Iter-RetGen)," Findings of EMNLP, 2023. arXiv:2305.15294. [arXiv](https://arxiv.org/abs/2305.15294)
- [99] J. Li, B. Hui, G. Qu, et al., "Can LLM already serve as a database interface? A big bench for large-scale database grounded text-to-SQLs (BIRD)," NeurIPS Datasets and Benchmarks, 2023. arXiv:2305.03111. [arXiv](https://arxiv.org/abs/2305.03111)
- [100] M. Pourreza, D. Rafiei, "DIN-SQL: Decomposed in-context learning of text-to-SQL with self-correction," NeurIPS, 2023. arXiv:2304.11015. [arXiv](https://arxiv.org/abs/2304.11015)
- [105] J. Jiang, K. Zhou, Z. Dong, et al., "StructGPT: A general framework for large language model to reason over structured data," EMNLP, 2023. arXiv:2305.09645. [arXiv](https://arxiv.org/abs/2305.09645)
- [111] K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, M. Fritz, "Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection," ACM AISec Workshop, 2023. arXiv:2302.12173. [arXiv](https://arxiv.org/abs/2302.12173)
- [119] J. X. Morris, V. Kuleshov, V. Shmatikov, A. M. Rush, "Text embeddings reveal (almost) as much as text," EMNLP, 2023. arXiv:2310.06816. [arXiv](https://arxiv.org/abs/2310.06816)
- [122] N. Muennighoff, N. Tazi, L. Magne, N. Reimers, "MTEB: Massive text embedding benchmark," EACL, 2023. arXiv:2210.07316. [arXiv](https://arxiv.org/abs/2210.07316)
- [141] L. Zheng, W.-L. Chiang, Y. Sheng, et al., "Judging LLM-as-a-judge with MT-Bench and Chatbot Arena," NeurIPS Datasets and Benchmarks, 2023. arXiv:2306.05685. [arXiv](https://arxiv.org/abs/2306.05685)
- [142] T. Gao, H. Yen, J. Yu, D. Chen, "Enabling large language models to generate text with citations (ALCE)," EMNLP, 2023. arXiv:2305.14627. [arXiv](https://arxiv.org/abs/2305.14627)

### 2022

- [14] S. Borgeaud, A. Mensch, J. Hoffmann, et al., "Improving language models by retrieving from trillions of tokens," ICML, 2022. arXiv:2112.04426. [arXiv](https://arxiv.org/abs/2112.04426)
- [21] T. Formal, C. Lassance, B. Piwowarski, S. Clinchant, "From distillation to hard negative sampling: Making sparse neural IR models more effective," SIGIR, 2022. arXiv:2205.04733. [arXiv](https://arxiv.org/abs/2205.04733)
- [26] G. Izacard, M. Caron, L. Hosseini, et al., "Unsupervised dense information retrieval with contrastive learning," TMLR, 2022. arXiv:2112.09118. [arXiv](https://arxiv.org/abs/2112.09118)
- [27] L. Wang, N. Yang, X. Huang, et al., "Text embeddings by weakly-supervised contrastive pre-training," arXiv:2212.03533, 2022. [arXiv](https://arxiv.org/abs/2212.03533)
- [29] J. Ni, C. Qu, J. Lu, et al., "Large dual encoders are generalizable retrievers," EMNLP, 2022. arXiv:2112.07899. [arXiv](https://arxiv.org/abs/2112.07899)
- [33] A. Kusupati, G. Bhatt, A. Rege, et al., "Matryoshka representation learning," NeurIPS, 2022. arXiv:2205.13147. [arXiv](https://arxiv.org/abs/2205.13147)
- [35] K. Santhanam, O. Khattab, J. Saad-Falcon, C. Potts, M. Zaharia, "ColBERTv2: Effective and efficient retrieval via lightweight late interaction," NAACL, 2022. arXiv:2112.01488. [arXiv](https://arxiv.org/abs/2112.01488)
- [127] H. Trivedi, N. Balasubramanian, T. Khot, A. Sabharwal, "MuSiQue: Multihop questions via single-hop question composition," TACL, 2022. arXiv:2108.00573. [arXiv](https://arxiv.org/abs/2108.00573)

### 2021

- [20] T. Formal, B. Piwowarski, S. Clinchant, "SPLADE: Sparse lexical and expansion model for first stage ranking," SIGIR, 2021. arXiv:2107.05720. [arXiv](https://arxiv.org/abs/2107.05720)
- [22] J. Lin, X. Ma, "A few brief notes on DeepImpact, COIL, and a conceptual framework for information retrieval techniques," arXiv:2106.14807, 2021. [arXiv](https://arxiv.org/abs/2106.14807)
- [23] A. Mallia, O. Khattab, T. Suel, N. Tonellotto, "Learning passage impacts for inverted indexes," SIGIR, 2021. arXiv:2104.12016. [arXiv](https://arxiv.org/abs/2104.12016)
- [25] L. Xiong, C. Xiong, Y. Li, et al., "Approximate nearest neighbor negative contrastive learning for dense text retrieval," ICLR, 2021. arXiv:2007.00808. [arXiv](https://arxiv.org/abs/2007.00808)
- [30] Y. Luan, J. Eisenstein, K. Toutanova, M. Collins, "Sparse, dense, and attentional representations for text retrieval," TACL, 2021. arXiv:2005.00181. [arXiv](https://arxiv.org/abs/2005.00181)
- [85] R. Nakano, J. Hilton, S. Balaji, et al., "WebGPT: Browser-assisted question-answering with human feedback," arXiv:2112.09332, 2021. [arXiv](https://arxiv.org/abs/2112.09332)
- [107] W. Chen, M.-W. Chang, E. Schlinger, W. Y. Wang, W. W. Cohen, "Open question answering over tables and text (OTT-QA)," ICLR, 2021. arXiv:2010.10439. [arXiv](https://arxiv.org/abs/2010.10439)
- [120] N. Thakur, N. Reimers, A. Rueckle, A. Srivastava, I. Gurevych, "BEIR: A heterogenous benchmark for zero-shot evaluation of information retrieval models," NeurIPS Datasets and Benchmarks, 2021. arXiv:2104.08663. [arXiv](https://arxiv.org/abs/2104.08663)
- [129] F. Petroni, A. Piktus, A. Fan, et al., "KILT: A benchmark for knowledge intensive language tasks," NAACL, 2021. arXiv:2009.02252. [arXiv](https://arxiv.org/abs/2009.02252)
- [143] S. Wang, S. Zhuang, G. Zuccon, "BERT-based dense retrievers require interpolation with BM25 for effective passage retrieval," ICTIR, 2021, pp. 317-324. DOI:10.1145/3471158.3472233. [DOI](https://doi.org/10.1145/3471158.3472233)

### 2020

- [1] P. Lewis, E. Perez, A. Piktus, et al., "Retrieval-augmented generation for knowledge-intensive NLP tasks," NeurIPS, 2020. arXiv:2005.11401. [arXiv](https://arxiv.org/abs/2005.11401)
- [13] K. Guu, K. Lee, Z. Tung, P. Pasupat, M.-W. Chang, "REALM: Retrieval-augmented language model pre-training," ICML, 2020. arXiv:2002.08909. [arXiv](https://arxiv.org/abs/2002.08909)
- [24] V. Karpukhin, B. Oguz, S. Min, et al., "Dense passage retrieval for open-domain question answering," EMNLP, 2020. arXiv:2004.04906. [arXiv](https://arxiv.org/abs/2004.04906)
- [34] O. Khattab, M. Zaharia, "ColBERT: Efficient and effective passage search via contextualized late interaction over BERT," SIGIR, 2020. arXiv:2004.12832. [arXiv](https://arxiv.org/abs/2004.12832)
- [60] R. Nogueira, Z. Jiang, R. Pradeep, J. Lin, "Document ranking with a pretrained sequence-to-sequence model," Findings of EMNLP, 2020. arXiv:2003.06713. [arXiv](https://arxiv.org/abs/2003.06713)
- [106] W. Chen, H. Zha, Z. Chen, W. Xiong, H. Wang, W. Y. Wang, "HybridQA: A dataset of multi-hop question answering over tabular and textual data," Findings of EMNLP, 2020. arXiv:2004.07347. [arXiv](https://arxiv.org/abs/2004.07347)
- [128] X. Ho, A.-K. Duong Nguyen, S. Sugawara, A. Aizawa, "Constructing a multi-hop QA dataset for comprehensive evaluation of reasoning steps (2WikiMultiHopQA)," COLING, 2020. arXiv:2011.01060. [arXiv](https://arxiv.org/abs/2011.01060)

### 2019

- [19] R. Nogueira, W. Yang, J. Lin, K. Cho, "Document expansion by query prediction," arXiv:1904.08375, 2019. [arXiv](https://arxiv.org/abs/1904.08375)
- [31] J. Johnson, M. Douze, H. Jegou, "Billion-scale similarity search with GPUs," IEEE Transactions on Big Data, 2019. arXiv:1702.08734. [arXiv](https://arxiv.org/abs/1702.08734)
- [59] R. Nogueira, K. Cho, "Passage re-ranking with BERT," arXiv:1901.04085, 2019. [arXiv](https://arxiv.org/abs/1901.04085)
- [125] T. Kwiatkowski, J. Palomaki, O. Redfield, et al., "Natural Questions: A benchmark for question answering research," TACL, 7, pp. 452-466, 2019. DOI:10.1162/tacl_a_00276. [DOI](https://doi.org/10.1162/tacl_a_00276)

### 2018

- [32] Y. A. Malkov, D. A. Yashunin, "Efficient and robust approximate nearest neighbor search using hierarchical navigable small world graphs," IEEE TPAMI, 2018. arXiv:1603.09320. [arXiv](https://arxiv.org/abs/1603.09320)
- [97] T. Yu, R. Zhang, K. Yang, et al., "Spider: A large-scale human-labeled dataset for complex and cross-domain semantic parsing and text-to-SQL task," EMNLP, 2018. arXiv:1809.08887. [arXiv](https://arxiv.org/abs/1809.08887)
- [126] Z. Yang, P. Qi, S. Zhang, et al., "HotpotQA: A dataset for diverse, explainable multi-hop question answering," EMNLP, 2018. arXiv:1809.09600. [arXiv](https://arxiv.org/abs/1809.09600)

### 2016

- [121] P. Bajaj, D. Campos, N. Craswell, et al., "MS MARCO: A human generated machine reading comprehension dataset," arXiv:1611.09268, 2016. [arXiv](https://arxiv.org/abs/1611.09268)

### 2009

- [18] S. Robertson, H. Zaragoza, "The probabilistic relevance framework: BM25 and beyond," Foundations and Trends in Information Retrieval, 3(4), pp. 333-389, 2009. DOI:10.1561/1500000019. [DOI](https://doi.org/10.1561/1500000019)
- [48] G. V. Cormack, C. L. A. Clarke, S. Buettcher, "Reciprocal rank fusion outperforms Condorcet and individual rank learning methods," SIGIR, 2009, pp. 758-759. DOI:10.1145/1571941.1572114. [DOI](https://doi.org/10.1145/1571941.1572114)

### 1994

- [50] E. A. Fox, J. A. Shaw, "Combination of multiple searches," TREC-2, NIST Special Publication 500-215, 1994, <https://trec.nist.gov/pubs/trec2/papers/txt/23.txt>.

## License

Released under the MIT License. See [LICENSE](LICENSE).
