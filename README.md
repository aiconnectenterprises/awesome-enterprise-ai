# Awesome Enterprise AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of practitioner resources for scaling AI in large organizations: governance frameworks and standards, agentic AI, RAG and context engineering, observability, security, data engineering, benchmarks, research and communities.

Enterprise AI teams need more than models. They need governance that satisfies regulators, evaluation they can trust, data platforms that can feed AI, and security controls for agents that take actions. This list collects official standards, open-source projects and practitioner guides that help, with one neutral line per resource.

## Contents

- [Governance frameworks and standards](#governance-frameworks-and-standards)
- [Regulation](#regulation)
- [Agentic AI](#agentic-ai)
- [Evaluation](#evaluation)
- [RAG and context engineering](#rag-and-context-engineering)
- [AI observability](#ai-observability)
- [AI security](#ai-security)
- [Data engineering for AI](#data-engineering-for-ai)
- [Benchmarks and research](#benchmarks-and-research)
- [Communities, events and webinars](#communities-events-and-webinars)
- [Contributing](#contributing)

## Governance frameworks and standards

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework) - Voluntary US framework for mapping, measuring, managing and governing AI risk.
- [NIST AI 600-1: Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) - Companion profile to the AI RMF covering risks specific to generative AI.
- [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) - International standard for an AI management system that organizations can certify against.
- [ISO/IEC 23894:2023](https://www.iso.org/standard/77304.html) - Guidance on AI risk management, aligned with ISO 31000.
- [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) - Cloud Security Alliance control framework for securing and governing AI systems, mapped to ISO/IEC 42001 and the NIST AI RMF.
- [OECD AI Principles](https://oecd.ai/en/ai-principles) - Intergovernmental principles for trustworthy AI adopted by OECD member countries and partners.
- [Agentic AI Governance: Where Humans Belong in the Loop](https://aiconnect.enterprises/magazine/agentic-ai-human-in-the-loop-risk-tiers-tool-boundary-att-sap-posit-revefi-rubrik/) - AI Enterprise Magazine article on risk tiers and human review points for AI agents.

## Regulation

- [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) - Official text of the European Union's risk-based AI regulation on EUR-Lex.
- [General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) - European Commission page for the voluntary code that helps providers of general-purpose AI models meet AI Act obligations on transparency, copyright and safety.

## Agentic AI

- [Model Context Protocol](https://modelcontextprotocol.io/) - Open protocol and specification for connecting AI applications to tools and data sources.
- [Agent2Agent (A2A) Protocol](https://github.com/a2aproject/A2A) - Open protocol for communication and interoperability between AI agents.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Open-source framework for building stateful, multi-step agent workflows as graphs.
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - Engineering guide to agent patterns, from simple workflows to autonomous agents.

## Evaluation

- [Inspect](https://inspect.aisi.org.uk/) - Open-source framework from the UK AI Security Institute for building LLM and agent evaluations.
- [HELM](https://crfm.stanford.edu/helm/) - Stanford CRFM's holistic, transparent evaluation of language models across scenarios and metrics.
- [Ragas](https://github.com/explodinggradients/ragas) - Open-source library for evaluating retrieval-augmented generation pipelines.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Open-source CLI for testing prompts, agents and RAG pipelines, including red-team scans.
- [τ-bench](https://github.com/sierra-research/tau-bench) - Benchmark for tool-using agents in simulated customer-service conversations with policy constraints.

## RAG and context engineering

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper (Lewis et al., 2020).
- [GraphRAG](https://github.com/microsoft/graphrag) - Open-source pipeline that builds knowledge graphs from documents to improve retrieval.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Open-source framework for connecting LLMs to enterprise data through ingestion, indexing and retrieval.
- [What Is Context Engineering?](https://aiconnect.enterprises/magazine/context-engineering-context-window-rag-agent-memory/) - AI Enterprise Magazine guide to the context window, RAG and agent memory.

## AI observability

- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) - Vendor-neutral standard for tracing LLM and agent calls.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Open-source tool for tracing, evaluating and troubleshooting LLM applications.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform for tracing, evaluation and prompt management.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - Open-source OpenTelemetry instrumentation for LLM providers, vector databases and agent frameworks.
- [NeoMundi Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) - Instruments AI interactions, returns behavior measurements and provides an observation ID for requesting signed evidence.
- [Data Observability vs. AI Observability for Scalable AI](https://aiconnect.enterprises/magazine/data-observability-vs-ai-observability-model-drift-inference-tables/) - AI Enterprise Magazine article on how the two disciplines differ and overlap.

## AI security

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - Community list of the most critical security risks for LLM applications.
- [MITRE ATLAS](https://atlas.mitre.org/) - Knowledge base of adversary tactics and techniques against AI systems.
- [Google Secure AI Framework (SAIF)](https://safety.google/cybersecurity-advancements/saif/) - Conceptual framework for securing AI systems.
- [NIST AI 100-2 E2025: Adversarial Machine Learning](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) - NIST taxonomy and terminology of attacks on machine learning systems and their mitigations.
- [PyRIT](https://github.com/Azure/PyRIT) - Microsoft's open-source Python Risk Identification Tool for red teaming generative AI systems.
- [garak](https://github.com/NVIDIA/garak) - Open-source scanner that probes LLMs for vulnerabilities such as prompt injection, jailbreaks and data leakage.
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - Open-source toolkit for adding programmable input, output and dialog guardrails to LLM applications.

## Data engineering for AI

- [Apache Iceberg](https://iceberg.apache.org/) - Open table format for large analytic datasets.
- [Delta Lake](https://delta.io/) - Open-source storage layer that adds ACID transactions to data lakes.
- [OpenLineage](https://openlineage.io/) - Open standard for collecting data lineage metadata across pipelines.
- [Unity Catalog](https://github.com/unitycatalog/unitycatalog) - Open-source catalog for governing data and AI assets, including tables, files, functions and models.
- [Apache Airflow](https://airflow.apache.org/) - Open-source platform to author, schedule and monitor data and ML workflows.

## Benchmarks and research

- [Stanford AI Index](https://hai.stanford.edu/ai-index) - Annual report tracking AI research, adoption, policy and economics.
- [MLCommons AILuminate](https://mlcommons.org/ailuminate/) - Industry benchmark for AI system safety risks.
- [SWE-bench](https://www.swebench.com/) - Benchmark for evaluating AI systems on real-world software engineering tasks.
- [AI Incident Database](https://incidentdatabase.ai/) - Searchable index of real-world harms and near-harms caused by deployed AI systems.
- [2026 AIQ Benchmark](https://aiconnect.enterprises/magazine/aiq-benchmark-2026/) - Survey of 539 enterprise data and AI decision-makers on how they prioritize, govern and buy AI.
- [2026 AIQ Benchmark key findings](https://aiconnect.enterprises/magazine/aiq-benchmark-2026-key-findings/) - Plain-text summary of the survey's main results.

## Communities, events and webinars

- [Enterprise AI Conferences 2027](https://github.com/aiconnectenterprises/enterprise-ai-conferences) - Directory of 2027 enterprise AI conferences and webinars by month, city and audience.
- [MLOps Community](https://mlops.community/) - Practitioner community for machine learning operations, with meetups and podcasts.
- [Hugging Face](https://huggingface.co/) - Open platform for sharing models, datasets and demos.
- [AI Connect webinars](https://aiconnect.enterprises/webinars/) - Free live webinars on agentic AI, AI governance, security and observability for enterprise teams.

## Contributing

Suggestions are welcome. Open an issue or pull request with the resource name, official link and a one-line neutral description. Resources should be useful to practitioners in large organizations, link to the official source, and be free to read. Marketing pages and paywalled content are not listed.

## License

[CC BY 4.0](LICENSE)

---

Maintained by [AI Connect](https://aiconnect.enterprises/?utm_source=github&utm_medium=referral&utm_campaign=directories).
