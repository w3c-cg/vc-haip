# High Assurance Profile for W3C Verifiable Credentials Data Model 2.0

**W3C Community Group — Initial Editor's Draft**  
**Date:** 11 December 2026  
**Version:** 0.1 (proposed outline and initial requirements)  
**Group:** [VC-HAIP Community Group](https://www.w3.org/community/vc-haip/)  
**Repository:** [w3c-cg/vc-haip](https://github.com/w3c-cg/vc-haip)

## Editors

- Ingo Wolf (Spherity)
- Malte Hermsen (Universität Duisburg-Essen)
- Sven Böckelmann (benelog GmbH & Co. KG)
- Federico Justus Denkena (Denkena Consulting, Individual CLA)

**Community Group Chair:** Susanne Guth-Orlowski (4TheRecord)

## Abstract

This document proposes a High Assurance Profile for credentials conforming to the W3C Verifiable Credentials Data Model (VCDM) 2.0, preserving the semantic expressiveness of the data model while restricting implementation choices sufficiently to achieve secure, interoperable issuance, storage, presentation and verification. Its initial focus is the European digital identity and trust framework, including Qualified Electronic Attestations of Attributes (QEAAs), electronic attestations issued by or on behalf of public sector bodies responsible for authentic sources (Pub-EAAs), and EU Company Certificates (EUCCs).

The profile defines a proposed trust model, credential constraints, cryptographic verification, issuer qualification checks, status validation, wallet assurance, holder binding and privacy safeguards. It aims to separate credential-level requirements from transport protocol choices, with explicit bindings for European regulatory use cases.

## Status of This Document

This is an initial working draft prepared from the kick-off discussion and proposed charter scope. It has not been reviewed, adopted or published by the Community Group. The editor names identify the editors nominated at the kick-off, not endorsement of this text. This document is not a W3C Recommendation, a compliance certification or legal advice.

All requirements below are proposals for discussion. Capitalized requirement terms are used in the sense of [BCP 14] only for proposed profile conformance. They do not purport to add statutory requirements to eIDAS. All unresolved choices are marked as open issues. References and regulatory mappings require continued review as EU implementing acts evolve.

## Table of Contents

1. [Scope and objectives](#1-scope-and-objectives)
2. [Terminology](#2-terminology)
3. [Regulatory framework](#3-regulatory-framework)
4. [Use cases](#4-use-cases)
5. [Architecture and trust model](#5-architecture-and-trust-model)
6. [Credential data model and semantics](#6-credential-data-model-and-semantics)
7. [Cryptographic securing mechanisms](#7-cryptographic-securing-mechanisms)
8. [Issuer trust and verification](#8-issuer-trust-and-verification)
9. [Wallet assurance and holder binding](#9-wallet-assurance-and-holder-binding)
10. [Lifecycle and status](#10-lifecycle-and-status)
11. [Issuance and presentation protocols](#11-issuance-and-presentation-protocols)
12. [Security and privacy](#12-security-and-privacy)
13. [Conformance and testing](#13-conformance-and-testing)
14. [Open issues and work items](#14-open-issues-and-work-items)
15. [References](#15-references)

## 1. Scope and objectives

The profile builds on existing W3C Recommendations. It is intended to narrow implementation options rather than redefine VCDM 2.0 or create a new credential data model.

Objectives:

- Preserve linked-data semantics and extensibility while defining deterministic validation rules.
- Define how a verifier establishes technical validity, issuer authority, and applicable attestation classification independently.
- Profile suitable cryptographic mechanisms, qualified signatures or seals, certificate validation, trusted-list processing and credential status.
- Define holder binding, including natural persons, legal persons, delegated representatives and wallet-controlled keys, where required by the relevant use case.
- Support privacy-preserving disclosure and secure credential lifecycle management.
- Define protocol-independent core requirements, then describe compatible protocol bindings, including OpenID4VC.
- Identify technical, standardisation and regulatory gaps that must be resolved for European deployment.

Out of scope: granting qualified status, certifying wallets or trust service providers, replacing authoritative sectoral schemas, prescribing national registration procedures, or claiming that W3C credentials are already accepted as regulated European attestations.

## 2. Terminology

| Term | Meaning in this draft |
| --- | --- |
| VC / VP | Verifiable credential / verifiable presentation under VCDM 2.0 |
| QEAA | Qualified Electronic Attestation of Attributes |
| Pub-EAA | Attestation issued by or on behalf of a public sector body responsible for an authentic source |
| QTSP | Qualified Trust Service Provider |
| EUCC | EU Company Certificate |
| EUID | European Unique Identifier for a company |
| EUDI Wallet | European Digital Identity Wallet |
| LoA High | Regulatory level of assurance High for electronic identification |
| HAIP | OpenID4VC High Assurance Interoperability Profile; distinct from LoA High |
| ARF | European Digital Identity Wallet Architecture and Reference Framework |
| Authentic source | Authoritative source recognised under applicable law |
| Holder binding | Evidence connecting presentation of a credential to an authorised holder or controlled key |
| Credential subject | Entity about which claims are made; not necessarily the holder or presenter |
| Relying party | Entity using verified claims to make a decision |

## 3. Regulatory framework

### 3.1 eIDAS 2.0

Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183, distinguishes QEAA and Pub-EAA requirements. Articles 45d–45f and Annexes V and VII are central to this profile. Article 22 addresses trusted lists; Articles 32 and 40 are relevant to qualified signature and seal validation. Article 45c constrains the use of attestation data in place of electronic identification for access to public services.

The profile MUST distinguish cryptographic verification from legally qualified status. Neither a valid VC proof nor a qualified certificate alone establishes that an attestation is a QEAA.

### 3.2 Implementing acts and format eligibility

Implementing Regulation (EU) 2025/1569, as amended, addresses service-provider and issuance requirements for QEAAs and Pub-EAAs. Its format requirements refer to the standards identified under Annex II of Implementing Regulation (EU) 2024/2979. The current text, including amendments such as Regulation (EU) 2026/1731, MUST be evaluated before asserting format eligibility.

The OpenID4VC HAIP 1.0 specification profiles SD-JWT VC and ISO mdoc. It is not itself proof of LoA High, and its supported formats do not automatically include VCDM 2.0 Data Integrity credentials.

**Regulatory gap:** An interoperable W3C profile may be technically viable without satisfying the currently prescribed format rules. The group must document each gap and identify whether a compatible encoding, additional recognised standard or regulatory change is needed.

### 3.3 Initial traceability matrix

| Regulatory topic | Relevant basis | Profile work |
| --- | --- | --- |
| Attestation identity, claims, issuer and validity | eIDAS Annexes V and VII | Section 6 field mapping |
| Qualified signature or seal | Annexes V and VII; Articles 32 and 40 | Sections 7–8 |
| QTSP and qualified service | Article 22 | Section 8 |
| Authentic source and public issuer authority | Articles 45e–45f | Section 8 |
| Final revocation | Articles 45d and 45f | Section 10 |
| Issuance and status requirements | Regulation 2025/1569, as amended | Sections 6–11 |
| Wallet security and certification | Regulations 2024/2979 and 2024/2981, as amended | Section 9 |
| Public-service authentication | Article 45c and applicable sector law | Use case 2 |
| EU Company Certificate | Directive 2017/1132, Article 16b, as inserted by Directive 2025/25 | Sections 4 and 6 |

This matrix is preliminary, not an exhaustive legal conformity assessment.

## 4. Use cases

### 4.1 UC-01: Higher education credentials for the labour market

**Scenario:** A graduate receives an electronic higher education credential based on European Digital Credentials for Learning (EDC), the European Learning Model (ELM) and VCDM. The graduate holds it in a wallet and presents the qualification, in whole or in part, to an employer or another authorised relying party, usually in another Member State and often many years after the award.

**Actors:** Awarding body (education institution); issuer, which is the awarding body itself or a provider acting on its behalf; authentic source; accrediting body; graduate (holder and subject); wallet; relying party (employer, recruitment system, recognition authority, another education institution).

#### 4.1.1 Why this use case

- The credential is personal and long-lived. A qualification stays relevant for decades, longer than keys, algorithms and sometimes the awarding body itself.
- Its value depends on facts outside the credential: the accreditation of the awarding body at the time of the award, and the meaning of the vocabularies that describe level, field and learning outcomes.
- The decisions it supports (hiring, admission, access to a regulated profession) are hard to undo.
- Existing practice is already based on W3C Verifiable Credentials: EDC uses JSON-LD and ELM, and according to Europass is sealed with JAdES. The profile should let this practice reach high assurance without flattening its semantics (see #10).

#### 4.1.2 Regulatory starting point

The Commission proposal COM(2026) 992 final ("Skills Portability Act", not yet adopted) sets the frame for qualifications in national qualifications frameworks:

- Digital qualification attestations are issued to EUDI Wallets as QEAAs or as Pub-EAAs (Article 3(1)).
- They comply with the W3C Verifiable Credential Data Model and use ELM as the common semantic model (Annex I).
- Member States communicate lists of awarding bodies, accreditations and qualifications, which the Commission makes public (Article 3(4)).
- Relying parties can verify that the attestation was issued by a designated issuer, that the qualification "was awarded by an awarding body accredited at the time of the award", that the attestation has not been tampered with, and that it "has not been suspended or revoked" (Article 7(1)).

**Regulatory dependency.** Today an attestation in this use case cannot be issued to an EUDI Wallet as a W3C Verifiable Credential alone, on any track:

- Electronic attestations of attributes issued to wallet units comply with at least one of the standards in Annex II to Implementing Regulation (EU) 2024/2979 (Article 4(1) of Implementing Regulation (EU) 2024/2977, as amended).
- The same applies to QEAAs and Pub-EAAs (Annex II to Implementing Regulation (EU) 2025/1569, as amended).
- That Annex II, as replaced by Implementing Regulation (EU) 2026/1731, contains clauses 2 to 6 of ETSI TS 119 472-1 V1.2.1, which cover SD-JWT VC and ISO/IEC mdoc. Clause 7 (JSON-LD W3C VC) is not included.
- Recital 1 of Implementing Regulation (EU) 2026/1731 states that wallets should also support the W3C VCDM format "when the new profiles on the W3C VCDM format are available".

UC-01 therefore depends on W3C VC being brought into that Annex. A testable high-assurance profile is one of the inputs that make this possible. Open point: recital 10 of Implementing Regulation (EU) 2024/2979 says wallets may support other formats for specific use cases; how this relates to Article 4(1) above is to be confirmed.

#### 4.1.3 Tracks

| Track | When it applies | Signature or seal |
| --- | --- | --- |
| Pub-EAA (main track) | Public awarding bodies, or a public sector body designated to issue on their behalf | Qualified, with a certificate that identifies the issuer as responsible for the authentic source or designated to act on its behalf (Article 45f(1)(b) eIDAS) |
| QEAA | A qualified trust service provider issues, verifying attributes against the authentic source | Qualified |
| Non-qualified EAA | What falls outside the proposal: private providers, credentials outside national frameworks, issuers outside the EU | Advanced or other |

The profile should state which requirements are common to the three tracks and which differ.

#### 4.1.4 Issuance variants

**Variant A: the awarding body issues and seals.** The institution is both the authentic source and the issuer. It needs its own qualified seal and, on the Pub-EAA track, the corresponding certificate and notification.

**Variant B: central issuance on behalf.** The institution remains responsible for its records. A central provider issues and seals on its behalf, so that institutions do not each have to procure and manage qualified seals. [Malte: German model, roles of the central services, legal basis for designation.]

In variant B the qualified seal is the provider's. The authority of the awarding body rests on data carried in the credential, so the profile must make that data verifiable:

- the identity of the awarding body on whose behalf the credential is issued;
- the mandate that entitles the provider to issue for that body;
- the accreditation of the awarding body for the qualification, as of the time of the award.

Points to settle for variant B:

1. Whether the central provider is a public sector body designated by the Member State (Article 3(46) eIDAS), which keeps the variant on the Pub-EAA track, or a qualified trust service provider (QEAA track).
2. How the issuer certificate identifies the authentic source. ETSI TS 119 412-6 V1.1.1 (clause 8.3, Annex A) carries it in the QcPSB statement, which appears to hold a single authentic source. If each institution is an authentic source, this implies one certificate per institution or an authentic source defined at an aggregate level.

#### 4.1.5 Mapping to the ETSI draft

Draft ETSI EN 319 472-1 V1.2.5 (public review, comments until 4 January 2027) defines the JSON-LD W3C VC realisation in clause 7. It is the closest existing specification and the profile should reuse its terms and identifiers where it restates them (see #11).

| Need in UC-01 | Draft EN 319 472-1 V1.2.5 | Gap for the profile |
| --- | --- | --- |
| Signal that the credential is a Pub-EAA or QEAA | 7.2.2 | None identified |
| Issuer identity, Member State, registration identifier | 7.2.4 | None identified |
| Issuance on behalf of the awarding body | 7.2.5 (`onBehalf`) | Verification rules |
| Mandate and accreditation | 7.2.10 (evidence types `mandate` and `accreditation`) | Accreditation evidence has no structure; link to the public lists of awarding bodies and accreditations |
| One subject per credential | 7.2.6 | EDC credentials that reference several entities |
| Contexts, vocabularies and schemas | 7.2.1 | No integrity protection or version pinning for `@context` and `credentialSchema` |
| Status | 7.2.11 | Suspension excluded for QEAA and Pub-EAA (see 4.1.6) |
| Holder binding | 7.5 (key, claim, biometric, none) | Presentation of claim-bound credentials |
| Qualified seal, enveloping proof | 7.6.3, 7.6.4 (JAdES) | None identified |
| Qualified seal, embedded proof | 7.6.5 | No cryptosuite; no rule for carrying the certificate reference |
| Presentation | Draft EN 319 472-2 V1.3.4, Annexes A and C | JOSE only; none for Data Integrity |

#### 4.1.6 Status: revocation and suspension

The proposal requires both. Where a qualification is withdrawn or suspended, the issuer "shall revoke or suspend" the attestation (Article 6(2)), and a suspended attestation is not evidence of the qualification "for the duration of the suspension" (Article 6(5)).

The current implementing rules allow only revocation for QEAAs and Pub-EAAs: the status "shall not support any other status values, such as suspension" (Annex II to Implementing Regulation (EU) 2024/2979, adaptation of EAA-4.2.11.1-06). The ETSI draft records the consequence in NOTE 2 to clause 7.2.11.1.

Proposal for the profile: the core supports suspension as a state distinct from revocation and reversible; the EU module restricts it for QEAAs and Pub-EAAs for as long as the EU rules do. This is a regulatory gap to report, not one the profile can close.

#### 4.1.7 Securing mechanism

UC-01 does not select one. Both are recorded:

- **Enveloping proofs (JOSE with JAdES).** Matches current EDC practice. In the ETSI draft this path is specified up to the qualified seal.
- **Embedded proofs (Data Integrity).** Keeps the linked-data model end to end and supports selective disclosure suites. Not yet specified for qualified seals.

[Malte: state of the discussion among German institutions and federal states.]

#### 4.1.8 Requirements derived from UC-01

Identifiers refer to the table in 4.3. Items marked "new" are proposed additions.

| ID | Requirement for UC-01 |
| --- | --- |
| REQ-01 | ELM semantics are preserved; the credential is not reduced to a flat set of claims |
| REQ-02 | The awarding body is identified as the authentic source, also when it is not the issuer |
| REQ-03 | Issuer authority is verifiable on each track, including mandate in variant B |
| REQ-04 | Qualified seal validation, for enveloping and for embedded proofs |
| REQ-05 | Holder binding suited to a personal credential [first iteration or later: to be decided] |
| REQ-07 | Validity and status, with revocation and suspension as distinct states |
| REQ-08 | Selective presentation, for instance the qualification without the full transcript |
| REQ-10 | Protocol binding and replay protection |
| new | Accreditation and mandate are verifiable as of the time of the award and of issuance, not only at verification time |
| new | Contexts, vocabularies and schemas are integrity-protected and versioned, so that meaning does not change after issuance |
| new | The credential remains verifiable over decades, including after the awarding body has merged or closed and after algorithms are deprecated |
| new | A record of what the verifier checked can be kept |

#### 4.1.9 Open issues for UC-01

1. Pub-EAA or QEAA for variant B (4.1.4, point 1).
2. Identification of the authentic source in the issuer certificate when one provider serves many institutions (4.1.4, point 2).
3. Migration from EDC on VCDM 1.1 to VCDM 2.0 without loss of ELM semantics.
4. Suspension for QEAAs and Pub-EAAs (4.1.6).
5. Holder binding from the first iteration.
6. Relation between Article 4(1) of Implementing Regulation (EU) 2024/2977 and recital 10 of Implementing Regulation (EU) 2024/2979 (4.1.2).

### 4.2 UC-02: Company authentication for DPP and EPREL (QEAA / EUCC)

**Scenario:** A company or its authorised representative authenticates to a Digital Product Passport (DPP) registry or the European Product Registry for Energy Labelling (EPREL) using an attestation of company identity. An EBWOID credential based on a national business register, such as the German register context discussed at the kick-off, is an initial example.

**Actors:** Business register, attestation provider, company, company representative or organisational wallet, registry operator and relying party.



### 4.3 Use-case requirements

| ID | Proposed capability | UC-01 | UC-02 |
| --- | --- | --- | --- |
| REQ-01 | VCDM semantic interoperability | Yes | Yes |
| REQ-02 | Authentic-source provenance | Yes | Yes |
| REQ-03 | Public issuer authority | Yes | Where applicable |
| REQ-04 | Qualified attestation service validation | Where applicable | Where applicable |
| REQ-05 | Holder/key binding | As required | As required |
| REQ-06 | Legal-person delegation | Not primary | Yes |
| REQ-07 | Validity and revocation | Yes | Yes |
| REQ-08 | Privacy-preserving presentation | Yes | As applicable |
| REQ-09 | EUCC company data mapping | No | Where applicable |
| REQ-10 | Protocol binding and replay protection | Yes | Yes |

## 5. Architecture and trust model



## 6. Credential data model and semantics



## 7. Cryptographic securing mechanisms

Candidate W3C mechanisms are Verifiable Credential Data Integrity 1.0 and Securing Verifiable Credentials using JOSE and COSE. The group has not selected a mandatory suite.


## 8. Issuer trust and verification

### 8.1 QEAA issuer validation



### 8.2 Pub-EAA issuer validation


### 8.3 Authentic-source verification


### 8.4 Verification result


## 9. Wallet assurance and holder binding


## 10. Lifecycle and status


## 11. Issuance and presentation protocols (OpenID4VC binding (tbd))


## 12. Security and privacy

Threat analysis must cover malicious or compromised issuers, authentic-source substitution, tampering, forged qualification evidence, untrusted contexts, proof replay, key theft, wallet impersonation, unauthorised corporate representatives, verifier impersonation, status rollback, downgrade attacks and over-disclosure.

## 13. Conformance and testing

Proposed conformance classes: issuer, holder/wallet, verifier, status provider, and protocol binding. Each class must have a separately testable requirement set. Optional EU-specific modules include QEAA, Pub-EAA and EUCC. A claim of profile conformance is not a claim of statutory qualification.

The group should develop machine-readable examples, positive and negative test vectors, interoperability fixtures, and a test suite. Values and example schemas remain TBD.

## 14. Open issues and work items

Proposed work items, not recorded resolutions or assigned commitments.

| ID | Work item | Priority |
| --- | --- | --- |
| ISSUE-1 | Establish timeline, milestones, review process and external liaison | High |

### Proposed deliverables

1. Use cases and requirements document
2. Core VCDM High Assurance Profile with normative validation rules.
3. European trust-framework and protocol binding modules.
4. Regulatory and standardisation gap report.

## 15. References

Candidate normative references and informative sources; final normative status and exact versions must be selected by the editors.

### W3C and technical specifications

- [VC-DATA-MODEL-2.0] [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/).
- [VC-DATA-INTEGRITY] [Verifiable Credential Data Integrity 1.0](https://www.w3.org/TR/vc-data-integrity/).
- [VC-JOSE-COSE] [Securing Verifiable Credentials using JOSE and COSE](https://www.w3.org/TR/vc-jose-cose/).
- [VC-BITSTRING-STATUS-LIST] [Bitstring Status List v1.0](https://www.w3.org/TR/vc-bitstring-status-list/).
- ETSI EN 319 401, general policy requirements for trust service providers; applicable version and additional ETSI validation and trusted-list standards TBD.

### EU legal and regulatory sources

- [eIDAS] [Regulation (EU) No 910/2014](https://eur-lex.europa.eu/eli/reg/2014/910/oj), as amended by [Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2024/1183/oj).
- [EAA-IA] [Implementing Regulation (EU) 2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj), as amended.
- [WALLET-CORE] [Implementing Regulation (EU) 2024/2979](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/oj), as amended.
- [WALLET-CERT] [Implementing Regulation (EU) 2024/2981](https://eur-lex.europa.eu/eli/reg_impl/2024/2981/oj), as amended.
- [WALLET-STANDARDS] [Implementing Regulation (EU) 2026/1731](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj).
- [EUCC] [Directive (EU) 2025/25](https://eur-lex.europa.eu/eli/dir/2025/25/oj), inserting Article 16b into Directive (EU) 2017/1132.
- [GDPR] [Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj).

### Informative sources

- [EUDI Wallet Architecture and Reference Framework](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework).
- [CGMN] [Community Group Meeting Notes](https://github.com/w3c-cg/vc-haip/blob/main/minutes/).

## Acknowledgements

This initial draft draws on the charter and the kick-off discussion, including input on Pub-EAAs, holder binding, cryptographic profiling, semantic richness, protocol independence and the two initial use cases. Contributions and editorial changes are subject to the applicable W3C Community Group agreements.
