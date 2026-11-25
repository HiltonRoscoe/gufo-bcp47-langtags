# Clause-to-phase map

BCP 47 language tags. Namespace `https://hiltonroscoe.com/ns/gufo/bcp47#`, prefix `bcp47`.

## Editions

| Document | Role | Pin |
|---|---|---|
| RFC 5646, September 2009 | Modeled language-tag edition. With RFC 4647, this is BCP 47. | `references/rfc5646.txt` |
| RFC 4647, September 2006 | Modeled language-range edition. | `references/rfc4647.txt` |

The board's source format is HTML. The rfc-editor HTML uses `span` classes rather than `h1`–`h6`, so the HTML extractor yields one region per file. The plain-text extractor recovers the section numbers, so the pin is the `.txt` publication. Both files are pinned, and the HTML is not, so the provisions are not doubled.

No technical corrigendum is incorporated. Errata are not folded into the RFC text.

- RFC 5646: erratum 5457 is reported, not verified (it would add a validity bullet already stated in section 2.2.2). Errata 8711 and 8712 are held for document update (registry Description fields, sections 3.1.5 and 3.5). None is in force. Sections 3.1.5 and 3.5 are outside this phase.
- RFC 4647: erratum 8838 is verified and editorial (18 March 2026). Section 2.2 cites "Section 3.2.2" for extended filtering; the section that describes it is 3.3.2. The pinned text is unchanged, and the recorded leaf is `4647:3.3.2`. Erratum 8287 is reported, not verified. Erratum 8253 is held for document update and concerns HTML anchors, not `rfc4647.txt`.

## Reference rows

Written before the grammar axioms. The same rows are in the comment on `ontology/grammar.ttl`. The spine imports only gUFO (`http://purl.org/nemo/gufo#`) and markup (`https://hiltonroscoe.com/ns/gufo/markup#`).

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup: publication, formal language, constraint, violation, amends, alignsWith | Import | The spine. `alignsWith` is not redeclared and is not asserted. A language tag is not an XML element. |
| `bcp47:LanguageTagLanguage`, `bcp47:LanguageRangeLanguage` | Subclass of `markup:FormalLanguage` | `ontology/grammar.ttl` |
| Subject RFCs | `markup:HostSpecification` | `ontology/grammar-abox.ttl`. RFC 5646 defines the tag language. RFC 4647 defines the range language. RFC 4647 is also `markup:ReferencedPublication` because RFC 5646 cites it. |
| ISO 639-1:2002, ISO 639-2:1998, ISO 639-3:2007, ISO 639-5:2008, ISO 15924:2004, ISO 3166-1:2006, ISO/IEC 646:1991 | `markup:InternationalStandard` and `markup:ReferencedPublication` | A-box. Code tables are not axioms. No local text is pinned. |
| UN M.49 Revision 4, June 1999 | `markup:NormativePublication` and `markup:ReferencedPublication` | A-box |
| RFC 4646, RFC 3066, RFC 1766 | Citation of an earlier tag edition | A-box. Not a second language-tag class. RFC 5646 obsoletes RFC 4646. RFC 4647 cites RFC 4646. |
| RFC 5234 (January 2008), RFC 4234 (October 2005) | Citation of the ABNF editions the two RFCs name | A-box. `gufo-rfc5234-abnf` is not imported. An ABNF rule is not a class here. |
| RFC 2026, RFC 2277, RFC 3339, RFC 5226, Unicode 5.0 (January 2007), UAX #14 (August 2006), SpecialCasing (March 2008) | Citation | A-box. Not imported. |
| RFC 2119 | Already `markup:rfc2119` | Not redeclared. The requirement-levels module is not imported, so `markup:IetfRfc` is not used. Subject RFCs are `markup:NormativePublication` and `markup:HostSpecification`. |
| Informative XML 1.0 Third Edition (February 2004), named by RFC 4647 | Not incorporated | gUFO-XML models Fifth Edition, 26 November 2008. Neither edition is imported. |
| grove, xdm, xpath-functions, serialization, citation | Not imported | The queue edge is markup only. |

Every new class is an abstract individual (`gufo:AbstractIndividual`) and asserts stereotype `gufo:AbstractIndividualType`. None is a quality, a relator, an event, or a Kind of `gufo:Object`. The attribute or element that spells a tag is not the tag class and is not a relator.

## Phases

| Phase | Module | What it owns |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class. |
| P2 | `ontology/grammar.ttl` and `ontology/grammar-abox.ttl` | The leaves below. One catalog, `cq/foundational-cq.ttl`, executed by `FoundationalGateTest`. |

## Leaves

Section numbers collide across the two RFCs (`2.1` is syntax in RFC 5646 and the basic range in RFC 4647). Coverage keys are `5646:2.1` and `4647:2.1`. `ontology/provisions.tsv` keeps the extractor's raw ids, in file order `references/rfc4647.txt` then `references/rfc5646.txt`. A recorded rationale is specific to the section. It does not use a boilerplate closure.

Character lengths in the ABNF and the order of subtags are not OWL restrictions. The encoded classes are the production structure: which slots exist, how many, and which closed lists. `bcp47:LanguageTag` is that structure. A later `xml:lang` uses this class.

| Leaf | Status | Addresses |
|---|---|---|
| `5646:2.1` Syntax | encoded | `bcp47:LanguageTag` and the slot classes. The generative form, the private-use tag, and the grandfathered tag are exhaustive and pairwise disjoint in the ways the productions require. Regular grandfathered tags are generative tags and are not decomposed. Irregular tags are not generative tags. Singleton `x` introduces every private-use sequence. An extension singleton is not `x`. |
| `5646:2.1.1` Formatting of Language Tags | recorded | Case folding is a US-ASCII map. OWL does not compute it. |
| `5646:2.2` Language Subtag Sources and Interpretation | recorded | Private-use and extension sequences are final and are not interleaved. Properties do not state order. |
| `5646:2.2.1` Primary Language Subtag | recorded | IANA rows from the four ISO 639 parts. The one primary slot is `5646:2.1`. |
| `5646:2.2.2` Extended Language Subtags | recorded | Prefix and Preferred-Value. Positions two and three are well-formed and permanently invalid. |
| `5646:2.2.3` Script Subtag | recorded | ISO 15924 via the registry, including Suppress-Script, and the order of the slot. At most one script is `5646:2.1`. |
| `5646:2.2.4` Region Subtag | recorded | ISO 3166-1:2006 and UN M.49. At most one region is `5646:2.1`. |
| `5646:2.2.5` Variant Subtags | recorded | Registry Prefix rows and character lengths. The repeatable slot is `5646:2.1`. |
| `5646:2.2.6` Extension Subtags | recorded | Extensions-registry assignment and each extension's own rules. The slot and the exclusion of singleton `x` are `5646:2.1`. |
| `5646:2.2.7` Private Use Subtags | recorded | Private agreement and reserved ISO ranges. Singleton `x` is `5646:2.1`. |
| `5646:2.2.8` Grandfathered and Redundant Registrations | recorded | The lists themselves are `5646:2.1`. Redundant registration is registry policy. |
| `5646:2.2.9` Classes of Conformance | recorded | Validity needs a dated registry and forbids repeated variants and singletons. There is no `ValidTag` class. |
| `4647:2` The Language Range | recorded | Case-insensitive matching and the wildcard as a sequence. No event class for a match. |
| `4647:2.1` Basic Language Range | encoded | `bcp47:BasicLanguageRange`. The example `bcp47:wildcardRange` is also an extended range, because `*` meets both productions. The two range classes are not disjoint. A range is not a language tag. |
| `4647:2.2` Extended Language Range | encoded | `bcp47:ExtendedLanguageRange` and `bcp47:LanguageRangeLanguage`. |
| `4647:2.3` The Language Priority List | recorded | Order and weights belong to the using protocol. |
| `4647:3.3.1` Basic Filtering | recorded | The walk is a procedure. |
| `4647:3.3.2` Extended Filtering | recorded | The walk is a procedure. Erratum 8838 points here. |
| `4647:3.4` Lookup | recorded | Truncation is a procedure. |
| `4647:3.4.1` Default Values | recorded | The using specification chooses the default. |

Examples in the A-box: `en-Latn-US` is a generative tag, `x-private` is a private-use tag, and `*` is both range classes. The grandfathered spellings are the `owl:oneOf` individuals in `ontology/grammar.ttl` (17 irregular, 9 regular).

## Not closed by this phase

Registry file format and maintenance (RFC 5646 section 3), formation, canonicalization, and private-use considerations (section 4), IANA, and security stay later phases. So do RFC 4647 sections 3.1, 3.2, and 4 through 6. This map does not mark those sections as leaves, so it does not close them.

Competency questions in `cq/foundational-cq.ttl` ask that the spine imports gUFO and markup, that the `en-Latn-US` example is a language tag, that the private-use example has singleton `x`, that the wildcard is a language range, that RFC 5646 defines the tag language, and that `zh-min-nan` is a generative tag. The negatives are the asserted disjointness of the generative form from a private-use tag, the asserted disjointness of an irregular tag from the generative form, and an inconsistency probe that types one individual as both.
