# Clause-to-phase map

Unicode Standard Annex #14, Unicode Line Breaking Algorithm, revision 57, dated 2026-09-01, Unicode 18.0.0. The pin is `references/tr14-57.html` (`https://www.unicode.org/reports/tr14/tr14-57.html`). The undated latest URL is not the pin. formalize-everything records this document as issued 2026-09-01, tracking `https://www.unicode.org/reports/tr14/`, with one normative reference: UAX #41. The pinned HTML links that reference to `tr41-38.html`. No corrigendum of revision 57 is pinned.

Section 7 of this revision withdraws the former pair-table implementation. The algorithm is the numbered rules. This ontology does not reconstruct a pair table.

Narrative class descriptions, customization examples, implementation notes, tests, history, acknowledgments, and the modification list are not leaves of this claim.

## How this ontology refers to others

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | gUFO 1.0.0 | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice |
| markup | middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| UAX #41 | Common References for Unicode Standard Annexes, `tr41-38.html`, as linked from this annex | `https://hiltonroscoe.com/ns/gufo/uax41#` models UAX #41 revision 38, 2026-10-01, Unicode 18.0.0 | T2. Citation in `ontology/references.ttl`. The spine does not import that ontology. A catalog key is not a line breaking class. No `alignsWith` |
| UAX #29 | Unicode Text Segmentation, catalog key UAX29 in that UAX #41 | `https://hiltonroscoe.com/ns/gufo/uax29#` models UAX #29 revision 49, 2026-09-01, Unicode 18.0.0 | T2. Citation in `ontology/references.ttl`. Not an import. A line break rule is not a segmentation boundary. No `alignsWith` |
| The Unicode Standard | Version 18.0.0 | `gufo-unicode-core` has no ontology | T4 in `ontology/foundational-abox.ttl`. Not an import |
| Unicode Character Database | the database for Unicode 18.0.0, including LineBreak.txt | none | T4. Not an import. No character class |
| UAX #11 | East Asian Width, catalog key UAX11 | no ontology | T4. Not an import. Width classes are not declared here |
| UTS #18 | Unicode Regular Expressions, catalog key UTS18 | no repository | T4. Not an import |
| UTS #51 | Unicode Emoji, catalog key UTS51 | repository has no ontology | T4. Not an import. Emoji-sequence classes are not declared here |
| UAX #9, UTS #55, UTS #35, CLDR, UTS #10, UAX #53, UTN #54 | mentioned | | Not incorporated. Not an import |

T1 matches nothing. Grove, XDM, the function library, and serialization are not this annex.

The citation-record module imports `https://hiltonroscoe.com/ns/gufo/citation#`. A reasoned module does not. The predicates are `cit:citedEdition`, `cit:modeledBy`, and `cit:modeledEdition`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class |
| P2 | `ontology/language.ttl`, `ontology/conformance.ttl` | The algorithm. The two conformance clauses |
| P3 | `ontology/definitions.ttl` | The eleven defined terms and the break notation |
| P4 | `ontology/line-break-classes.ttl` | The forty-nine classes of Table 1. The character-database assignment is recorded |
| P5 | `ontology/rules.ttl` | The forty-four rules and their order. The first-match scan, the external properties, and the deleted pair table are recorded |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`.

## Type / token

A line breaking class is an abstract individual, not a character. A numbered rule is an abstract individual, not a scan of a string. The algorithm is a formal language, an abstract individual. The annex is a normative publication, an object. Conformance clauses are constraints. The three rule marks are not the direct and indirect readings: those two readings say whether spaces stand between the classes.

LB1 replaces AI, CB, CJ, SA, SG, and XX. The default replacement is stated for AI, SG, XX, and CJ. SA is not given one default, because the choice depends on General_Category, which this ontology does not own. CB is not given one default, because LB1 leaves it to an outside criterion.

No owner axiom of `markup:Constraint` is false of a line break rule or of a conformance clause. No owner axiom of `markup:FormalLanguage` is false of the algorithm. The table groups are subclasses of the line breaking class: no owner axiom is false of them.
