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
