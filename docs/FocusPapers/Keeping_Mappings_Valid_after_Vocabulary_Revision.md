# Keeping Mappings Valid when a Source Vocabulary is Revised

The paper [Semantic Interoperability in Data Spaces](https://internationaldataspaces.org/download/52879/?tmstv=1777540498) states that models must be traceably modifiable during their lifecycles (chapter 2, Update scenario). It also states that a mapping may be standardized and certified by the Data Space Instance and is developed by the Service Providers (section 3.5.2). The paper does not describe what happens to an existing mapping after the vocabulary on one side has been revised.

This matters because a revised edition can keep the identifier of a term and change its definition. A mapping to that term still validates, although it may no longer say what its authors meant. This article proposes one use case for section 4 of the paper that closes this gap without adding a role, a component or a protocol.

## Use case

| Item | Content |
| --- | --- |
| Name | Keeping mappings valid when a source vocabulary is revised |
| Description | A national standard vocabulary is mapped to an ISO ontology, with the edition recorded on both sides. When a source edition is revised, the affected mappings are found and checked again before new use. |
| Interoperability (EIF) | Semantic, organizational |
| Scenario | Updating |

## Pattern

1. The mapping records the version of the vocabulary on each side. The Simple Standard for Sharing Ontological Mappings (SSSOM) already has fields for this, so no new format is needed.
2. When one side publishes a new edition, the mappings that refer to the previous edition are listed.
3. The party that certifies the mapping, as described in section 3.5.2 of the paper, checks the listed mappings again before they are used for new exchanges.

## Example

Seabury Solutions mapped 12 terms of KS X 2505:2025, a Korean national standard for materials development data, to ISO/FDIS 23726-3 (Industrial Data Ontology), with the edition recorded on both sides.

Neither standard has been revised yet. The revision step was therefore tested once on a separate set of 12 unit mappings and a revision that was made up for the test. The checks cover format only, and nobody outside Seabury has reviewed the mappings. Section 4 of the paper asks for real-life use cases, so this example should be read as an early case that the Working Group Architecture may find too early.

## Open questions

- Is a Focus Paper the right place for this article until it can be merged into the Semantic Interoperability paper?
- Who should review the mapping examples before they are cited?
- Which edition of the Semantic Interoperability paper should the use case refer to once that paper moves to GitHub?
