# ESG

**Evidence Supported Granularity Expert Fusion for Multimodal Knowledge Graph Completion**

Yiming Wang, Qian Li, Yongkang Liu, Chengwei Qin  
Accepted at the 41st AAAI Conference on Artificial Intelligence (AAAI 2027).

> **Code release:** We are preparing the implementation for public release. The code will be published in this repository.

## Overview

ESG predicts missing links in multimodal knowledge graphs. Given a query such as *(film, director, ?)*, it uses known facts with the same relation to identify which visual and textual cues help distinguish candidate answers.

ESG combines this evidence with graph structure at two levels. It first estimates the reliability of each modality for a candidate. It then uses specialized experts to model how pairs of modalities agree, differ, or complement each other when ranking candidates.

We evaluate ESG on three multimodal knowledge graph completion benchmarks: MKG-W, MKG-Y, and DB15K.
