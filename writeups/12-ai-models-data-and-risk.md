# 12. AI Models and Data: Core Concepts and Security Risks

**Category:** AI and data fundamentals  
**Evidence source:** AI Models & Data  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

AI systems depend on data, model design, training or adaptation processes, deployment context, and human use. Understanding the data lifecycle is essential for evaluating both model performance and security risk.

## 1. Model, data, training, and inference

A model is a parameterized computational system that maps inputs to outputs. Training adjusts model parameters using data and an objective. Validation supports model and hyperparameter decisions. A test set estimates performance on data kept separate from those decisions. Inference is the process of using a trained model to generate a prediction, classification, recommendation, or generated response.
Data may be structured, such as database rows, or unstructured, such as images, documents, audio, and text. Data provenance, collection purpose, consent or legal basis, labeling quality, representativeness, and retention all affect whether the system can be trusted.

## 2. Common model families

Supervised learning uses examples with labels or target values. Unsupervised learning searches for structure without supplied labels. Reinforcement learning optimizes behaviour through feedback or rewards. Deep learning uses multi-layer neural networks. Generative models learn patterns that allow them to produce new content such as text, images, code, or audio.
These categories are broad. A real AI system may combine several approaches, retrieval components, rules, external tools, or human review.

## 3. Data quality and evaluation

Important data-quality dimensions include accuracy, completeness, consistency, timeliness, provenance, relevance, and representativeness. Poor labels, missing values, biased sampling, duplicates, leakage, or distribution shifts can produce misleading results.
Keep training, validation, and test data logically separated. Prevent information from the future or target label from leaking into features. Choose metrics that match the real decision. Report uncertainty, base rates, subgroup performance where appropriate, and known limitations rather than relying on a single accuracy number.

## 4. AI security and privacy risks

Data poisoning can influence training or retrieval content. Sensitive training data may be memorized or exposed. Model extraction attempts to reproduce a model through queries. Prompt injection can manipulate how a language-model application interprets untrusted content. Insecure tool integration can allow model output to trigger unsafe actions. Supply-chain risks can arise from datasets, pretrained models, plugins, libraries, and hosting services.
Mitigations depend on the system: provenance and access control for data; robust evaluation; least-privilege tool permissions; isolation of untrusted input; human approval for consequential actions; monitoring; privacy review; and an incident response plan.

## 5. Applying the NIST AI RMF

The NIST AI Risk Management Framework organizes risk work around four functions: GOVERN, MAP, MEASURE, and MANAGE. GOVERN establishes policies, accountability, and risk culture. MAP establishes context and identifies risks. MEASURE assesses and tracks risks. MANAGE prioritizes and responds to them.
The functions are intended to be iterative and applied across the AI lifecycle. They are not a one-time checklist and should be tailored to the system, its intended use, and the possible impacts on people and organizations.

## 6. A practical AI system review

Document the intended use, users, data sources, model or provider, external integrations, permissions, and human oversight. Identify what data is sent to the model and what is retained. Test the system against representative and adversarial inputs within an approved environment. Record performance limits and failure handling. Decide what actions the system may take autonomously and what requires a human decision.

## Key takeaways

- Data quality and provenance directly influence model reliability.
- Train/validation/test separation helps prevent misleading evaluation.
- AI security spans data, model, application, tools, users, and deployment context.
- The NIST AI RMF uses Govern, Map, Measure, and Manage.

## Knowledge check

1. What is the purpose of a test set?
2. Give two examples of AI-specific or AI-amplified security risks.
3. What are the four NIST AI RMF functions?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-ai-security.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-ai-security.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [NIST — Artificial Intelligence Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI Resource Center — AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
