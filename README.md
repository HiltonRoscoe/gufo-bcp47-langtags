# gUFO-BCP 47 Language Tags

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/bcp47#`. Turtle prefix `bcp47`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


The subject editions are RFC 5646 (September 2009) and RFC 4647 (September 2006), which together are BCP 47. Both are pinned as plain text in `references/`. The rfc-editor HTML has no `h1`–`h6` headings, so the extractor would collapse each HTML file to one region; the text extractor recovers the section numbers. No verified technical erratum changes those texts. RFC 4647 erratum 8838 (verified, editorial, 18 March 2026) corrects a cross-reference in section 2.2 from 3.2.2 to 3.3.2. The clause map names the other errata and says which are not in force.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file under `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is a test dependency. No PDF is committed. Copyright policy is `original` (`ci/policy.properties`): ontology wording is original, and that value selects RFC 2119 extraction.

Pins in `ci/upstream.lock`: `gufo-harness` `5dcc208cdd1a5a9a20d4139408342d7806c3acdc` (current master, not tag `v0.1.0`), `gufo-coverage` `19796f63140573fccad9bebe2a8a2bc4ac0a22b3`, `gufo-markup` `9cd022461ae88ef8bef2cfca6b50bdcbe718b3d5`. The layout comes from `gufo-spec-archetype` `3f6325ee09f5019aab52a29f24d89942ff9286a9`. PowerShell is not required to read the ontology. `sh ./mvnw test` is the gate. The sibling checkout `../gufo-markup` supplies the markup import.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `bcp47:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/rfc5646.txt         RFC 5646, September 2009
references/rfc4647.txt         RFC 4647, September 2006
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl spine A-box, no individuals
ontology/grammar.ttl           language-tag and language-range grammar
ontology/grammar-abox.ttl      examples and cited publications
ontology/clauses.ttl           leaf manifest for the grammar phase
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/foundational-cq.ttl         competency questions the gate executes
docs/clause-map.md             clause to phase map and reference rows
```

## Event-B

The grammar module is the closure document for clauses 5646:2.1, 4647:2.1, and 4647:2.2. It imports the spine, and the spine imports gUFO and markup. A language tag, a subtag, and a language range are co-existing individuals. Their productions, cardinalities, disjointness, and subtag order stay in OWL. Subtag order is a shape, not a phase.

One transition is refined. Clause 4647:2.2 says extended filtering ignores a wildcard that is not in the first position, and clause 4647:3.3.2 repeats that skip. The development is `eventb/wildcard-ignore/`. The range stays an `bcp47:ExtendedLanguageRange` individual. There is no event class for a match, and the machine does not add one. `phase` and the position are machine state.

Every other procedure stays unrefined. No class in `https://hiltonroscoe.com/ns/gufo/bcp47#` or `https://hiltonroscoe.com/ns/gufo/bcp47#grammar` carries the clause number of case folding, registry membership, registration, canonicalization, tag truncation, basic filtering, lookup, or the choice of default. Those sentences are recorded. Where the edition names more than one after-state and does not choose, the sentence is recorded as unresolved. The registry is `eventb/wildcard-ignore-coverage.ttl`. It imports the Event-B coverage vocabulary and does not import the grammar. The reasoned modules do not name that vocabulary.

The spine stays class-free. Do not fill it with a `gufo:Kind` of `gufo:Object`. `bcp47:LanguageTag` is the class a later `xml:lang` uses. The attribute that spells the tag is not that class. Modules of this specification import the spine. Do not add classes to another specification's namespace.

A normative production is encoded, or recorded with a rationale that names an expressivity limit. The grammar phase is included in `FoundationalGateTest` so one Maven test is the gate.
