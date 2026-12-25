# Product scope

## Product boundary

AntibodyDesignForge is intended to support computational antibody discovery and protein-engineering research for exploring therapeutic antibody candidates.

The stated concept includes sequence and structure modeling, design optimization, and traceable research evidence. Its boundary is computational candidate exploration and research workflow support.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Antibody discovery | Organize computational research aimed at exploring therapeutic antibody candidates. | Part of the stated product concept; supported research questions remain open. |
| Sequence and structure modeling | Include computational sequence and structure context in candidate exploration. | Part of the stated product concept; representations, models, and validation remain undecided. |
| Design optimization | Support comparison and optimization of computational design candidates. | Part of the stated product concept; objectives and evaluation criteria remain open. |
| Protein engineering | Cover protein-engineering research related to antibody candidate exploration. | Part of the stated product concept; the broader scope requires definition. |
| Research evidence | Preserve traceability around computational candidate exploration. | Part of the stated product concept; evidence and provenance requirements remain open. |

## Product-level expectations

The concept suggests that future research workflows should be:

- clear about the computational context of each candidate exploration;
- explicit about assumptions and limitations;
- traceable to the supporting research evidence;
- careful to distinguish computational output from experimental observation; and
- understandable to the researchers reviewing the work.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Non-goals and boundaries

- **Not proof of therapeutic efficacy.** Computational exploration does not establish efficacy or therapeutic suitability.
- **Not an experimental validation claim.** No expression, binding, functional, preclinical, or clinical result is claimed.
- **Not a clinical product.** No diagnosis, treatment, clinical decision, or patient-facing use is established.
- **Not a laboratory protocol.** These documents do not provide experimental procedures or operational wet-lab instructions.
- **Not a proven deployed platform.** This documentation does not establish implementation, customer adoption, production operation, or scientific performance.

## Scope still to be resolved

- initial research users and supported research settings;
- supported antibody candidate types and research questions;
- sequence and structure data expectations;
- model and computational evidence requirements;
- design-comparison and optimization evaluation criteria;
- provenance, reproducibility, and evidence retention expectations;
- relationship between computational outputs and independent experimental observations;
- data rights, sensitivity, security, and access controls; and
- compatibility, distribution, and support expectations.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe model architectures, training procedures, sequence-generation methods, optimization algorithms, datasets, laboratory protocols, databases, APIs, compute topology, programming languages, or deployment arrangements.
