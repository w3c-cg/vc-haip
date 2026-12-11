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

### 4.1 UC-01: Higher education credentials for the labour market (Pub-EAA)

**Scenario:** A graduate receives an electronic higher education credential based on European Digital Credentials for Learning (EDC) and VCDM. The graduate presents their qualification to an employer or another authorised relying party.

**Actors:** Education institution or authorised public issuer, authentic source, graduate, wallet, employer or qualification recognition service.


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
