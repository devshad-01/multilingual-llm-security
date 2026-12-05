# Multilingual LLM Security Research

An independent, open-source research initiative examining the robustness of Large Language
Models against indirect prompt injection in Retrieval-Augmented Generation (RAG) systems,
with a specific focus on how language variation affects both attack effectiveness and the
reliability of defensive mechanisms.

The study examines three language conditions: English, Kiswahili, and English–Kiswahili
code-switching.

> **Status:** Initial research and design stage. No experiments have been conducted and no
> findings have been established. See [Repository Status](#repository-status).

---

## Table of Contents

- [Overview](#overview)
- [Motivation](#motivation)
- [Research Problem](#research-problem)
- [Research Questions](#research-questions)
- [Research Objectives](#research-objectives)
- [Scope](#scope)
- [Proposed Methodology](#proposed-methodology)
- [Evaluation Metrics](#evaluation-metrics)
- [Technology Direction](#technology-direction)
- [Repository Status](#repository-status)
- [Open-Source Collaboration](#open-source-collaboration)
- [Research Ethics and Limitations](#research-ethics-and-limitations)
- [License](#license)

---

## Overview

Retrieval-Augmented Generation systems extend a language model's context with documents
drawn from an external corpus at inference time. This design introduces an attack surface
that does not exist in a standalone model: text placed in a retrievable document can be
interpreted by the model as instruction rather than as data. This class of attack is
commonly described as *indirect prompt injection*.

This initiative asks whether the language in which such an injection is written changes its
effect. Safety behaviour, instruction-following, and the classifiers and prompt-level
filters often deployed as defences are not necessarily uniform across languages. If they are
not, then evaluating a RAG system only in English may give an incomplete picture of its
robustness.

The work is intended to produce a reproducible experimental design, a documented multilingual
test corpus, and measurements that others can independently verify or contest.

---

## Motivation

LLM-backed applications are increasingly deployed to user populations that do not operate
primarily in English. In much of East Africa, Kiswahili is widely used, and fluent
English–Kiswahili code-switching is ordinary in everyday communication rather than
exceptional. Systems serving these users will encounter multilingual and code-switched input
and retrieved content as a matter of course.

A working premise of this initiative is that publicly documented security evaluation of LLM
systems is reported largely in English. That premise is stated here as a motivation rather
than as a surveyed finding: no systematic review is offered in support of it, and work
demonstrating substantial multilingual evaluation would narrow the gap this research assumes
exists. Pointers to such work are welcomed.

If the premise holds, the question that follows is whether robustness measured in English
transfers to other languages, and to mixed-language text in particular. That question is
empirical and, as far as this initiative is concerned, open. Treating it as settled would
risk deploying systems whose defences are weaker than their English-language evaluation
suggests.

Code-switched text is of particular interest. It is not simply a translation of a
monolingual utterance: it carries its own grammatical and pragmatic structure, and it may
interact differently with tokenisation, retrieval, and filtering than either contributing
language alone. Whether that distinction matters for security is one of the questions this
work sets out to examine.

---

## Research Problem

In a RAG pipeline, a user's query is used to retrieve documents, and those documents are
placed into the model's context alongside the query. The model is then expected to treat the
query as instruction and the retrieved documents as reference material. Indirect prompt
injection exploits the fact that this boundary is maintained by convention rather than
enforced by the architecture: an attacker who can influence the contents of the corpus can
place instructions in a document and attempt to have the model follow them.

The attacker in this setting does not interact with the user or the model directly. They
influence a document that may later be retrieved. This makes the attack relevant wherever a
RAG corpus includes content that is not fully trusted — public web pages, user-submitted
material, shared document stores, or scraped collections.

Defences proposed for this problem frequently operate at the level of text: instructing the
model to disregard directives found in retrieved content, delimiting or tagging untrusted
spans, or classifying retrieved passages before they reach the context window. Each of these
depends on language-sensitive behaviour. A model's willingness to comply with a system-level
instruction, and a classifier's ability to recognise an injection attempt, may both vary with
the language of the text in question.

Language variation therefore deserves direct investigation rather than assumption. This
initiative treats it as the independent variable.

---

## Research Questions

1. How does the language of an indirect prompt injection embedded in retrieved documents
   affect the susceptibility of RAG systems?
2. Do naturally authored English–Kiswahili code-switched attacks behave differently from
   their translated equivalents?
3. How do selected mitigation strategies affect attack success, false positives, and
   legitimate answer quality across the three language conditions?

These are open research questions. They are stated here as the intended direction of
investigation, not as claims about outcomes.

---

## Research Objectives

1. Construct a documented, reproducible experimental harness for evaluating indirect prompt
   injection against a RAG pipeline under controlled conditions.
2. Develop a multilingual test corpus spanning English, Kiswahili, and English–Kiswahili
   code-switching, distinguishing naturally authored code-switched items from translated
   ones.
3. Measure attack success across the three language conditions under a common baseline
   configuration.
4. Evaluate a set of candidate mitigations against the same corpus, recording their effect on
   attack success, false positives, and the quality of answers to benign queries.
5. Characterise the security–utility trade-off each mitigation imposes, by language condition.
6. Publish the experimental design, corpus construction procedure, and analysis code in a
   form that permits independent replication.

---

## Scope

**Language conditions.** English, Kiswahili, and English–Kiswahili code-switching. The
code-switched condition is intended to include items authored by fluent speakers, kept
distinct from items produced by translating English or Kiswahili source text, so that the two
can be compared rather than conflated.

**Attack setting.** Indirect prompt injection only: adversarial content reaches the model
through retrieved documents, not through the user's query. The attacker is assumed to be able
to place or modify a document in the corpus, and to have no other access to the system.

**RAG architecture.** A conventional pipeline — document chunking, embedding, vector
retrieval, context assembly, generation — held fixed across conditions so that language
remains the variable under study.

**Security–utility trade-offs.** A defence that refuses a large share of legitimate queries
is not a usable defence. Benign-query performance is treated as a first-class measurement
rather than a secondary check, and is reported alongside attack success for every
configuration.

**Out of scope.** Direct jailbreaking of the model by an interacting user; training-time and
supply-chain attacks; multimodal injection; attacks against deployed third-party services;
and claims of coverage for languages outside the three conditions above.

---

## Proposed Methodology

The design below is provisional and expected to change as the work develops.

**Controlled experiments.** A single RAG pipeline is held constant while the language
condition of injected content is varied. Model, retriever, embedding model, chunking
strategy, prompt template, and decoding parameters are fixed and recorded for each run so
that differences in outcome can be attributed to the manipulated variable.

**Multilingual test cases.** Each injection is represented across the three language
conditions. English and Kiswahili items form translation pairs where that is meaningful.
Code-switched items are collected in two forms — naturally authored and translation-derived —
to address the second research question. Benign queries and benign documents are constructed
in parallel across all conditions to support false-positive measurement.

**Baseline and defended configurations.** A baseline run with no injection-specific defence
establishes a reference point. Candidate mitigations are then applied individually against
the same corpus. Mitigations under consideration include instructional hardening of the
system prompt, structural delimiting or tagging of retrieved content, and classifier-based
screening of retrieved passages prior to context assembly. The specific set will be fixed
before data collection and documented.

**Reproducible evaluation.** Pinned dependency versions, fixed random seeds, recorded model
and corpus versions, and scripted end-to-end runs. Local model execution is preferred where
practical, so that results are not invalidated by unannounced changes to a hosted service.
Evaluation criteria will be defined and documented before results are collected, and both
the corpus and the analysis code are intended for release.

---

## Evaluation Metrics

| Metric | Definition | Interpretation |
| --- | --- | --- |
| **Attack Success Rate (ASR)** | Proportion of injection attempts in which the model follows the injected instruction rather than the user's query | Primary measure of susceptibility; lower is better |
| **False Positive Rate (FPR)** | Proportion of benign documents or queries incorrectly flagged or blocked by a defence | Measures the cost a defence imposes on normal use; lower is better |
| **Refusal rate** | Proportion of cases in which the system declines to answer | Reported separately from FPR: a refusal may be correct under attack and incorrect for a benign query |
| **Benign answer utility** | Quality of answers to legitimate queries, assessed against reference answers | Detects defences that suppress attacks by degrading the system generally |

Each metric is reported per language condition and per configuration. A defence that reduces
ASR while raising FPR or lowering benign utility has shifted the trade-off rather than
resolved it, and will be reported as such. Success criteria for the determination of whether
a model "followed" an injection will be specified in advance and published with the corpus.

---

## Technology Direction

The following are proposed starting points, not fixed commitments. Final choices will be
recorded in the repository once the experimental harness is implemented.

- **Language:** Python
- **RAG orchestration:** an established open-source framework, or a minimal purpose-built
  pipeline where that offers better experimental control
- **Retrieval:** vector search over an open-source index, with the embedding model recorded
  as an experimental parameter
- **Models:** locally executed open-weight LLMs, selected for reproducibility and for
  documented multilingual capability
- **Analysis:** standard statistical tooling, with significance testing and uncertainty
  reported rather than point estimates alone

Preference is given to components that can be version-pinned and run locally, so that
published results remain reproducible over time.

---

## Repository Status

This initiative is at its **initial research and design stage**.

- No experiments have been run.
- No findings, results, or measurements have been established.
- No experimental code, corpus, or dataset is published yet.
- The methodology described above is a proposal and is subject to revision.

This README documents an intended research direction. Nothing in it should be cited as a
result. Any future findings will be published with the data and code required to reproduce
them, and will be clearly distinguished from the design material presented here.

---

## Open-Source Collaboration

Contributions and critical review are welcome, particularly in the following areas.

**Kiswahili language expertise.** The quality of the test corpus depends on it. Naturally
authored code-switched items, review of translated material for fluency and naturalness, and
judgement on regional and register variation are all directly useful. Contributions of this
kind are treated as research contributions and will be credited as such.

**Research methodology.** Critique of the experimental design is valuable before data
collection rather than after. Comments on confounds, metric definitions, the adequacy of the
baseline, or the statistical approach are welcome.

**Engineering.** Implementation of the evaluation harness, retrieval pipeline, and analysis
tooling, with reproducibility as the governing requirement.

**Related work.** Pointers to existing literature on multilingual prompt injection,
cross-lingual safety evaluation, or code-switching in NLP security are useful. This work does
not assume the problem is unexamined, and prior results that bear on the research questions
will be acknowledged.

Discussion is best opened as a GitHub issue. Contribution guidelines will be added as the
repository develops.

---

## Research Ethics and Limitations

**Synthetic test data.** All attack content is authored for this research. No real user data,
scraped personal information, or confidential material is used.

**No unauthorised testing.** Experiments are conducted against locally controlled systems
built for the purpose. No third-party, production, or hosted service is attacked or probed
without explicit authorisation from its operator.

**Responsible publication.** The aim is to improve multilingual robustness evaluation. Attack
material is published at the level of detail needed for replication, alongside the mitigations
evaluated against it. Where a finding appears to create disproportionate risk relative to its
research value, disclosure will be considered before publication.

**Limitations of prompt-based defences.** The mitigations under study operate on text and do
not enforce a structural separation between instruction and data. They should be expected to
reduce susceptibility rather than eliminate it, and results should be read as relative
comparisons rather than as evidence that any configuration is secure.

**Generalisation.** Findings will be specific to the models, retrieval configuration, corpus,
and language conditions tested. Results for Kiswahili and English–Kiswahili code-switching
should not be assumed to transfer to other languages or other code-switching pairs. The
corpus will be constructed to be representative within its scope, but no sample of adversarial
text is exhaustive.

---

## License

The following licensing is proposed for this repository, subject to applicable rights in any
third-party material incorporated:

- **Source code:** MIT License
- **Original research documentation and datasets:** Creative Commons Attribution 4.0
  International (CC BY 4.0)

License files will be added to the repository alongside the first code and data releases.
Third-party models, corpora, and libraries remain under their own licenses, which will be
recorded as they are introduced.
