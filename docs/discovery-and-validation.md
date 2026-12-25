# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AntibodyDesignForge product concept. It is not an approved execution plan, scientific protocol, architecture, or release gate.

## Users and research context

- Who is the primary intended research user?
- Which antibody-discovery or protein-engineering research workflows matter most?
- Which research questions are in scope for the initial product concept?
- What existing tools and evidence workflows do intended users rely on?
- What would make a computational candidate exploration meaningfully useful to a research team?

## Computational scope and evidence

- Which sequence and structure context is relevant to the intended research use cases?
- What evidence is needed to understand the provenance and limitations of a computational candidate?
- How should model assumptions and uncertainty be communicated?
- Which criteria are appropriate for comparing computational candidates?
- How can computational outputs be reproduced and independently reviewed?
- What constitutes a sufficiently traceable research record?

## Experimental and therapeutic boundaries

- Which independent evidence stages should be distinguished in the product experience?
- How should computational predictions be separated from experimental observations?
- What evidence is required before any claim about expression, binding, function, safety, or therapeutic suitability could be considered?
- How should the product avoid implying preclinical or clinical validation where none exists?
- Which institutional, biosafety, regulatory, or other review obligations may apply to future research settings?

## Data, rights, and security

- What rights and permissions apply to sequence, structure, literature, and research datasets?
- Which sources have licensing or redistribution restrictions?
- How should sensitive, proprietary, or unpublished research data be protected?
- What access controls, retention, deletion, and audit expectations apply?
- What provenance is needed to identify the origin and permitted use of research evidence?

## Product evaluation

- Which representative research scenarios should be used to evaluate the product experience?
- What makes a computational result understandable and reviewable?
- How should missing, malformed, unauthorized, stale, or contradictory inputs be handled?
- Which evaluation criteria can be assessed independently, and which require expert judgment?
- What evidence would support any future claims about model performance or candidate quality?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative research inputs, the described product workflow should preserve the relevant computational context and record its assumptions.
2. Candidate-related outputs should be traceable to the input evidence and applicable versions of data definitions or computational methods, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated research conclusions.
4. Access boundaries should protect proprietary research information, and sensitive actions should be auditable where relevant.
5. Computational outputs should be clearly distinguished from independent experimental, preclinical, and clinical evidence.
6. Reproducibility and independent review expectations should be defined before any scientific performance claim is made.

## Evidence required before claims are made

Do not claim candidate quality, binding, functional activity, safety, therapeutic efficacy, preclinical success, clinical validity, or regulatory readiness without evidence appropriate to the exact claim and an appropriate independent review.

Useful evidence may eventually include representative research records, provenance checks, reproducibility assessments, expert review criteria, data-rights verification, security tests, and feedback from intended research users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, model family, sequence or structure representation, training dataset, optimization method, computational workflow, laboratory protocol, experimental partner, database, API, compute environment, deployment platform, delivery form, or release process.

Those decisions should follow validated research needs, data rights, independent scientific evidence, and measurable requirements rather than being inferred from this discovery note.
