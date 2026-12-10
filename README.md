# gUFO-Unicode Line Breaking Algorithm

A gUFO specification ontology of Unicode Standard Annex #14, revision 57. Namespace `https://hiltonroscoe.com/ns/gufo/uax14#`. Turtle prefix `uax14`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Unicode Standard Annex #14, Unicode Line Breaking Algorithm, revision 57, 2026-09-01, Unicode 18.0.0. The pin is `references/tr14-57.html`. The undated latest URL is not the pin. formalize-everything records the document as issued 2026-09-01, tracking `https://www.unicode.org/reports/tr14/`, and records UAX #41 as its normative reference. The pinned HTML links that reference to `tr41-38.html`.

Section 7 withdraws the former pair-table implementation. The numbered rules are the algorithm.

The gate re-extracts `references/tr14-57.html` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Reference rows

The spine imports gUFO and markup only. UAX #41 and UAX #29 are T2 citations in `ontology/references.ttl`, which the gate does not load. The Unicode Standard, the character database, UAX #11, UTS #18, and UTS #51 are T4. No character class is declared here. The rows are in `docs/clause-map.md`.

## Gate

```powershell
./ci/gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uax14:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against Unicode Standard Annex #14, revision 57, 2026-09-01, Unicode 18.0.0, in `references/tr14-57.html`. No corrigendum of that revision is pinned.

No Event-B context, machine, or coverage registry is added. Revision 57 states behavior, and none of it passes the refinement check in that skill. There is no `eventb/` directory, no Camille text, and no Rodin save. The OWL modules keep the sentences the procedure leaves in OWL.

A leaf with `cov:addressedBy` takes its closure from the file that declares the addressed term. Each of those files imports the spine `https://hiltonroscoe.com/ns/gufo/uax14#`, which imports gUFO and markup and declares no domain class. `ontology/references.ttl` records citations and is not an import. An alignment is not an import. A class declared in a module the closure document does not import is not a carrier.

| Leaf | Closure document |
|---|---|
| `2-definitions` | `https://hiltonroscoe.com/ns/gufo/uax14#definitions` |
| `4-1-conformance` | `https://hiltonroscoe.com/ns/gufo/uax14#conformance` |
| `5-1-line-break-classes` | `https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes` |
| `6-line-breaking-algorithm` | `https://hiltonroscoe.com/ns/gufo/uax14#language` |
| `6-rule-order` | `https://hiltonroscoe.com/ns/gufo/uax14#rules` |
| `6-1-non-tailorable-rules` | `https://hiltonroscoe.com/ns/gufo/uax14#rules` |
| `6-2-tailorable-rules` | `https://hiltonroscoe.com/ns/gufo/uax14#rules` |

`5-character-assignments`, `6-first-match`, `6-external-properties`, and `7-deleted-pair-table` address no term. No class, object property, datatype property, or named individual in a declaring module carries any of those clause numbers. Each of those sentences is recorded against all five declaring documents:

- `https://hiltonroscoe.com/ns/gufo/uax14#language`
- `https://hiltonroscoe.com/ns/gufo/uax14#conformance`
- `https://hiltonroscoe.com/ns/gufo/uax14#definitions`
- `https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes`
- `https://hiltonroscoe.com/ns/gufo/uax14#rules`

The procedure stops there. It does not pick `#rules` in order to reach `uax14:LineBreakRule`, and it does not pick `#definitions` in order to reach `uax14:RuleSymbol`.

| Clause | Reading |
|---|---|
| 2, eleven terms | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#DefinedTerm; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#DefinedTerm.` LD1 through LD11 are that closed set. LD1 and LD4 name line fitting and the choice of one opportunity. The annex places both processes with higher-level layout, outside this algorithm, so they add no after-state in this closure. |
| 2, three marks | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#RuleSymbol; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#RuleSymbol.` The marks are a required break, a refused break, and a permitted break. |
| 2, spacing | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#SpacingBreak; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#SpacingBreak.` Direct and indirect are the two readings of an opportunity that does or does not depend on intervening spaces. |
| 2, LD5 | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes.` LD5 says the property's values are the classes of Table 1. `#definitions` does not import that document. |
| 2, LD6 | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` LD6 is the set of characters that share one property value. That set is the character database, and this repository declares no character class. |
| 4.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#ConformanceClause; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#ConformanceClause.` UAX14-C1 and UAX14-C2 are that pair. C1 requires the mandatory breaks, the opportunities, and the refusals of section 6.1, and disclosure when section 6.2 is tailored. C2 requires disclosure of a higher-level override and documentation of any departure from section 6.1. Those duties cite section 6. The produced break is that section's sentence. |
| 5.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakClass; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#LineBreakClass.` Table 1 is the closed set of forty-nine classes. The five table groups are subclass enumerations and are pairwise disjoint. A description that restates a numbered rule is that rule's sentence. |
| 5, character assignment | Recorded against the five module IRIs. The data files assign each code point one class. This ontology declares no character, and the character database has no ontology IRI in this repository. |
| 6, the algorithm | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakingAlgorithm; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#LineBreakingAlgorithm.` The algorithm is one formal language. |
| 6, the result | `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakingAlgorithm; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#definitions.` Section 6 decides each position with a required, refused, or permitted break, and the algorithm yields the break opportunities of section 2. The marks and the opportunity are declared in `#definitions`. The classes taken as input are declared in `#line-break-classes`. `#language` imports neither document. |
| 6, rule order | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; class: Shape; claim: order https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule.` `uax14:immediatelyPrecedes` lists the forty-four rules. The rules are present together, and the chain produces no break. The shape is not a phase. |
| 6.1, the set | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#NonTailorableRule; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#NonTailorableRule.` LB1 through LB12 are that closed set. |
| 6.2, the set | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax14#TailorableRule; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax14#TailorableRule.` LB12a through LB31 are that closed set, disjoint from the non-tailorable rules. An alternate formulation is allowed when its effect is the same and the section 6.1 breaks stay in force. |
| 6.1–6.2, a break mark | Each rule whose statement writes a required, refused, or permitted break is its own sentence. The patterns differ, and the status is the same. `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#definitions.` The mark is a rule symbol. `#rules` imports the spine only. The rules are LB2, LB3, LB4, LB5, LB6, LB7, LB8, LB8a, LB11, LB12, LB12a, LB13, LB14, LB15a, LB15b, LB15c, LB15d, LB16, LB17, LB18, LB19, LB19a, LB20, LB20a, LB21, LB21a, LB21b, LB22, LB23, LB23a, LB24, LB25, LB26, LB27, LB28, LB28a, LB29, LB30, LB30a, LB30b, and LB31. LB9 and LB10 state a class treatment and are the rows below. |
| 6.1, LB1, outside criteria | `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; carrier: none; class: Undetermined; claim: unresolved.` LB1 resolves AI, CB, CJ, SA, SG, and XX by criteria the algorithm leaves outside itself. The edition names no single replacement class for that case. CB is in the list, and the default table names no class for CB. |
| 6.1, LB1, default table | `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes.` Absent an outside criterion, AI, SG, and XX resolve to AL, CJ resolves to NS, and SA resolves to CM or AL according to General_Category. The result is a line breaking class. `#rules` does not import `#line-break-classes`. General_Category has no ontology IRI in this repository. |
| 6.1, LB9 | `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes.` LB9 treats a combining sequence as the base class for later rules, with ZWJ treated as CM, except after BK, CR, LF, NL, SP, or ZW. The statement writes no break mark. The class later rules see is declared in `#line-break-classes`. |
| 6.1, LB10 | `event: https://hiltonroscoe.com/ns/gufo/uax14#LineBreakRule; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax14#line-break-classes.` A combining mark or ZWJ that LB9 did not attach is treated as AL, and as the general category, East Asian width, and extended-pictographic value of U+0041. AL is a line breaking class `#rules` does not import. The three property values have no ontology IRI in this repository. |
| 6.1, emergency break | `event: none; carrier: none; class: Undetermined; claim: unresolved.` After LB3 the annex says emergency breaking usually allows a break anywhere when no legal break exists. It names no single required result. |
| 6, first match | Recorded against the five module IRIs. Section 6 applies the rules in order. Each rule after the first has an implicit otherwise, and the first rule that matches decides the position. No class carries clause number `6-first-match`, so the procedure names no event and no carrier. |
| 6, external properties | Recorded against the five module IRIs. No class carries clause number `6-external-properties`. Section 5 and the rules LB1, LB10, LB15a, LB15b, LB19, LB19a, LB30, and LB30b consult East Asian width, General_Category, or Extended_Pictographic. UAX #11 has no ontology. The character database and UTS #51 have no ontology IRI in this repository. LB1 and LB10 keep the rows above. The break mark of LB15a, LB15b, LB19, LB19a, LB30, and LB30b stays the break-mark sentence above. |
| 7 | Recorded against the five module IRIs. Section 7 withdraws the former pair-table implementation and states no pair-table behavior. |

The enumerations and the rule order are the passages whose carriers sit inside the closure, and they are state-independent. Every passage that distinguishes a position before a rule from the position after it produces a rule symbol or a line breaking class this closure does not import, or the leaf has no closure document. LB1's outside criteria and the emergency break name no single after-state. There is no abstract machine and no refinement.

## Layout

```
references/tr14-57.html          pinned edition
ontology/foundational.ttl        spine. Imports gUFO and markup. No domain class
ontology/language.ttl            the algorithm
ontology/conformance.ttl         UAX14-C1 and UAX14-C2
ontology/definitions.ttl         LD1 through LD11 and the break notation
ontology/line-break-classes.ttl  the forty-nine classes of Table 1
ontology/rules.ttl               the forty-four numbered rules, in order
ontology/references.ttl          T2 citation records. Not reasoned
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one Coverage- entry per leaf
cq/                              competency questions the gate executes
docs/clause-map.md               clause to phase map
```

Upstreams in `ci/upstream.lock` are branch names. Callers of `gufo-ci` use `@main`.
