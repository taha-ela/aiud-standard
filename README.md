# AI Use Disclosure (AIUD)

**A plain-language, modular way to disclose how artificial intelligence was involved in making a work.**

**Status:** Proposal / public draft  
**Version:** 0.1  
**Short name:** AIUD  
**Suggested repository name:** `aiud-standard`

AIUD gives creators a consistent way to tell readers, viewers, users, and other audiences whether AI was consulted, assisted, co-created, or generated part or all of a work.

It is designed to work across writing, visual art, music, video, research, data, software, design, translation, education, and other fields.

> **AIUD is a disclosure framework, not a licence, legal text, certification, AI detector, or judgment of quality.**

## At a glance

| Code | Category | Plain-language meaning |
|---|---|---|
| **M0** | **HUMAN-M** | No relevant AI involvement in developing the work. |
| **M1** | **AI-CONSULTED** | AI was consulted about the work, but its output did not influence the work. |
| **M2** | **AI-ASSISTED** | AI input influenced the process or decisions; the human made the substantive work. |
| **M3** | **AI-CO-CREATED** | Human and AI both made substantial contributions to the final work. |
| **M4** | **AI-GENERATED / HUMAN-REWORKED** | AI made the main content; a human substantially reworked it. |
| **M5** | **AI-GENERATED / MINIMAL HUMAN CHANGES** | AI made practically all substantive content, with limited human changes. |

The codes are **process categories, not a score or a scale of quality**. M4 is not automatically “more AI” than M3 in every situation; the category describes the production route.

## The defining rule: HUMAN-M is strict

**M0 — HUMAN-M** is reserved for work developed without AI assistance, contribution, influence, or work-related AI consultation.

A person cannot claim HUMAN-M merely because they did not copy an AI answer. For example, if someone asks a generative AI system a question about fruit while developing a sentence about bananas, and then independently writes “Bananas are yellow,” the sentence does not qualify as HUMAN-M. The AI was consulted about the work's subject area, even though its answer did not mention bananas and no wording was copied. That is at least **M1 — AI-CONSULTED**.

See the full rule and edge cases in [the standard](STANDARD.md#4-m0--human-m).

## How to use AIUD

1. Identify the work and, where useful, its components (text, images, audio, code, research, etc.).
2. Assign a category to each component that had relevant AI involvement.
3. Use **MIXED** as the overall label when components have different categories.
4. Briefly describe what AI did and what the human did.
5. Name the AI tools if useful; tool names are optional in the basic disclosure.

A ready-to-copy disclosure is in [`templates/DISCLOSURE-TEMPLATE.md`](templates/DISCLOSURE-TEMPLATE.md), with examples in [`examples/`](examples/).

## Repository contents

- [`STANDARD.md`](STANDARD.md) — the full proposed specification and category definitions.
- [`templates/DISCLOSURE-TEMPLATE.md`](templates/DISCLOSURE-TEMPLATE.md) — a reusable disclosure form.
- [`examples/`](examples/) — sample disclosures and boundary cases.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — how to suggest improvements.
- [`CHANGELOG.md`](CHANGELOG.md) — version history.
- [`AIUD-SELF-DISCLOSURE.md`](AIUD-SELF-DISCLOSURE.md) — disclosure for the creation of this initial draft.

## A note on inspiration and affiliation

AIUD borrows the idea of making a complex framework understandable through a simple public-facing summary and more detailed supporting documentation. It is independently proposed and is **not affiliated with, endorsed by, or part of Creative Commons**. AIUD does not grant permissions over the work it describes.

## Status and feedback

This is an early proposal. The category boundaries, especially the distinction between M1 and M2 and the treatment of AI features embedded in everyday software, should be tested against real examples before a stable release.

Open an issue or submit a pull request with a concrete example, proposed wording, or a case the current categories cannot describe clearly.

## Reuse and public-domain dedication

The original project materials in this repository are dedicated to the public domain using **CC0 1.0 Universal**, to the extent the project maintainers hold rights that can be waived. See [`LICENSE`](LICENSE) for the complete CC0 legal code.

CC0 is a public-domain dedication, not an ordinary copyright licence. It is intended to be permanent and irrevocable to the fullest extent permitted by law. It allows copying, modification, redistribution, and commercial use without requiring permission or attribution. Attribution and a link back to this project are nevertheless appreciated.

CC0 does not waive trademark or patent rights, privacy or publicity rights, or rights belonging to other people. Third-party material and material identified as excluded from this dedication remain subject to their own terms. The dedication applies only to rights the person applying it is entitled to dedicate. Because this repository was developed with AI assistance, the maintainers do not claim that every element necessarily qualifies for copyright protection or that they own rights in every possible contribution.

**AIUD itself remains a disclosure framework, not a licence or legal text.** CC0 applies to the project materials describing the framework; it does not turn AIUD's disclosure categories into legal rules or grant rights in third-party works that use AIUD.
