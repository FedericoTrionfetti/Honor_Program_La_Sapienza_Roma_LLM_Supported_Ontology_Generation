# LLM-Supported Ontology Generation

Ontology engineering remains a fundamentally knowledge-intensive and error-prone discipline. While Large Language Models (LLMs) present a promising avenue for the semi-automatic bootstrapping of knowledge graphs, their capacity to adhere to formal knowledge representation principles requires rigorous empirical validation. 

This repository contains the replication and extension of the methodological framework established by [Lippolis et al. (2025)](https://github.com/dersuchendee/Onto-Generation) to evaluate the efficacy of a cost-accessible, instruction-tuned model in generating minimal, competency question (CQ)-centric ontology modules.

## 🔬 Experimental Setup

Utilising the **HospitalS** user story from the *SemanticWebCourse* dataset, this study contrasts the performance of **Gemini 3.1 Flash Lite** against a **GPT-4** baseline. 

The experimental design encompasses four configurations:
- **Independent Generation** vs **Incremental Generation**
- **Memoryless CQbyCQ** vs **Ontogenia** prompting techniques

The multi-dimensional evaluation framework comprises:
1. `OOPS!` pitfall detection
2. SPARQL-based coverage verification
3. Structural parsimony analysis
4. A symmetric *LLM-as-judge* qualitative assessment

## 📂 Repository Structure

- `1. Framework_HospitalS.ipynb`: Pipeline configuration and ontology module generation framework.
- `2.0.0 Valutazione_HS.ipynb`: Evaluation script and metrics calculation for outputs.
- `2.0.1 Valutazione_HS.ipynb`: Secondary evaluation notebook.
- `OutputsHospitalS/`: Contains the generated outputs (CSV, OWL, RDF) from the Gemini model.
- `Confronto_Gemini_vs_GPT4_C/`: Contains comparison metrics and evaluations between Gemini 3.1 Flash Lite and GPT-4.

## 📊 Key Findings

The empirical results reveal a behaviour that is **configuration-dependent**:

1. **Context Isolation**: When context is kept isolated (Independent configurations & Incremental × Memoryless CQbyCQ), **Gemini 3.1 Flash Lite** demonstrates markedly superior logical rigour and ontological parsimony. It generates substantially fewer superfluous elements (12–23 vs 68–70) and achieves perfect SPARQL-verified strict coverage across all fifteen competency questions.
2. **Contextual Degradation**: Under cumulative context accumulation (Incremental × Ontogenia), Gemini's attention degrades rapidly, yielding only 3 of 15 strictly modelled CQs against GPT-4's 14 of 15.
3. **GPT-4 Baseline**: Conversely, the GPT-4 baseline is consistently characterised by pervasive conceptual bloat and recurrent hierarchical contradictions.

Ultimately, this research substantiates the viability of lightweight, instruction-tuned models as reliable assistants in ontology engineering, **provided their deployment enforces strict contextual boundaries and CQ-driven prompting paradigms.**

## 👨‍💻 Author
**Federico Trionfetti**
Data Science Master's Degree (Honor Program) - Sapienza University of Rome
