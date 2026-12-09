# Rodela Post-Quantum Security Verification Catalog Standard

**Document:** RPRS 0.1  
**Status:** Draft for review  
**Date:** 2026-12-09  
**Author:** Rodela.ai  
**Copyright:** Copyright (c) 2026 RODELA.AI. All rights reserved.

## Abstract

The post-quantum algorithms are standardized. The missing layer is evidence. This document defines the Rodela Post-Quantum Security Verification Catalog Standard, RPRS 0.1, the normative contract for the catalog, the evidence model, the verification levels, and the report produced by a conforming implementation.

RPRS is a Rodela standard for Rodela products and a public reference for review. It does not define cryptographic algorithms. Algorithms and protocols are defined by NIST, the IETF, and other standards bodies. RPRS defines how to identify them, how to record the evidence, and how to report what was and was not evaluated.

## 1. Scope

RPRS applies to the catalog and to these artifacts:

- source code;
- configuration;
- gateway and API definitions;
- Git repositories;
- text and prompts.

For each artifact, an implementation MUST produce an inventory of cryptographic algorithms and an evidence record for each occurrence. It MUST also report coverage, including the artifacts that were not evaluated.

RPRS does not apply to:

- defining or approving cryptographic algorithms;
- vulnerability databases or CVE feeds;
- certification of a system as post-quantum;
- runtime enforcement;
- binary analysis or SBOM generation in version 0.1.

## 2. Normative references

The following documents are normative for the algorithm and protocol vocabulary:

- NIST FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard.
- NIST FIPS 204, Module-Lattice-Based Digital Signature Standard.
- NIST FIPS 205, Stateless Hash-Based Digital Signature Standard.
- NIST SP 800-208, Recommendation for Stateful Hash-Based Signature Schemes.
- NIST SP 800-227, Recommendations for Key-Encapsulation Mechanisms.
- NIST IR 8547, Transition to Post-Quantum Cryptography Standards.
- IETF RFC 10024, Post-Quantum Traditional Hybrid Key Agreement Mechanisms for TLS 1.3.
- IETF RFC 9954, Hybrid Key Exchange in TLS 1.3.
- IETF RFC 10042, Post-Quantum Traditional Hybrid Key Exchange with ML-KEM for SSH.
- IETF RFC 9941, Hybrid Streamlined NTRU Prime and X25519 for SSH.
- IETF RFC 9980, Post-Quantum Cryptography in OpenPGP.
- OWASP CycloneDX 1.7, Cryptography Bill of Materials, ECMA-424.
- NSA CNSA 2.0, Commercial National Security Algorithm Suite 2.0, as a profile where applicable.

FIPS 206 (FN-DSA) and FIPS 207 (HQC) are in development. An implementation MUST treat them as candidates, not as final standards.

## 3. Terms

**Algorithm.** A cryptographic primitive or parameter set, such as RSA, ML-KEM-768, or Ed25519.

**Artifact.** A source file, configuration file, gateway definition, Git object, text file, or prompt.

**Occurrence.** A location in an artifact where an algorithm identifier or usage is detected.

**Evidence.** The information that supports an occurrence: location, fragment, method, confidence, and coverage.

**Direct evidence.** Evidence from source code, configuration, a gateway definition, or a signature that the artifact contains or requests an algorithm.

**Declared evidence.** A mention in text or a prompt. It records intent or a claim, not runtime behavior.

**Unknown.** No sufficient evidence. Unknown is not the same as clean.

**Readiness level.** A level from 0 to 3 that describes the public-key algorithm evidence for an artifact.

**Catalog.** The machine-readable list of algorithms, families, statuses, aliases, standards, and references.

## 4. Algorithm catalog

The catalog MUST be a versioned data file named `algorithms.yaml` and MUST conform to the catalog contract defined by this standard.

Each entry MUST contain:

- a stable `id`;
- a human-readable `name`;
- a `family` from `kem`, `signature`, `key-exchange`, `hash`, `symmetric`, or `protocol`;
- a `status` from `pqc`, `hybrid`, `classical`, `quantum-broken`, `classically-broken`, `deprecated`, `weakened`, `acceptable`, `candidate`, or `unknown`;
- one or more `aliases`;
- one or more `references` to a primary source.

An entry MAY contain `standards`, `notes`, and migration dates.

The catalog MUST NOT contain a claim that an algorithm is approved unless a final standard exists. An implementation MUST reject duplicate IDs, duplicate aliases, invalid families, invalid statuses, and entries without references.

The catalog is data. Adding an algorithm or an alias MUST NOT require changing application code.

## 5. Evidence model

Every occurrence MUST contain:

- `algorithm_id`;
- `pattern_id`;
- `path`;
- `line` and `column` when available;
- `evidence`, the smallest useful fragment;
- `confidence` from `high`, `medium`, or `low`;
- `artifact` type;
- `context`, such as code, config, gateway, signature, or declared;
- `evidence_kind` from `direct`, `declared`, or `unknown`.

An occurrence in code, configuration, a gateway definition, or a signature is direct evidence. An occurrence in text or a prompt is declared evidence. An implementation MUST NOT use declared evidence to raise a readiness level.

If an implementation cannot determine an algorithm, it MUST mark the occurrence or the coverage as unknown. It MUST NOT infer an algorithm from a library version, a runtime version, or a package version.

## 6. Artifact rules

An implementation MUST detect the artifact type before applying patterns. It SHOULD support these artifact types:

- code: source files with a recognized language extension;
- config: configuration files with TLS, SSH, certificate, or cryptographic settings;
- gateway: OpenAPI, JWT, mTLS, and TLS policy definitions;
- Git: repository content and, where implemented, commit and tag signatures;
- text: documentation, policies, and prompts.

An implementation MUST skip binary files and symlinks. It MUST NOT execute code, hooks, filters, scripts, or package installers from the artifact.

## 7. Readiness levels

The level applies to the artifact, not to an organization.

**Level 0.** The artifact contains direct evidence of classical or quantum-broken key establishment, or only classical signature evidence.

**Level 1.** At least one key establishment is hybrid or post-quantum, signatures are classical, and a classical fallback may remain.

**Level 2.** At least one key establishment is hybrid or post-quantum, at least one signature is hybrid or post-quantum, and a classical fallback may remain.

**Level 3.** Key establishment and signatures are post-quantum, and no classical fallback remains.

**Unknown.** The implementation has no direct public-key evidence, or has only one side of the public-key pair (key establishment without signatures, or signatures without key establishment). The report MUST say unknown, not clean.

A `candidate` algorithm does not raise the level. A protocol version, hash, or symmetric algorithm does not by itself establish a public-key readiness level.

## 8. Report and CBOM

An implementation MUST produce a report containing:

- the level and whether it is known;
- the inventory of algorithms found;
- every occurrence with evidence;
- counts by status;
- coverage, including files scanned, files skipped, artifact kinds evaluated, and reasons for not evaluating;
- errors and warnings.

The report MUST NOT describe itself as a certification.

An implementation SHOULD emit a CycloneDX 1.7 CBOM with:

- `bomFormat` equal to `CycloneDX`;
- `specVersion` equal to `1.7`;
- components of type `cryptographic-asset`;
- `cryptoProperties.assetType` equal to `algorithm`;
- an evidence occurrence for each detection.

The CBOM is the interoperable inventory. RPRS is the interpretation.

## 9. Conformance

An implementation is RPRS 0.1 conformant only if it:

1. loads and validates the catalog;
2. rejects invalid data instead of guessing;
3. emits the required evidence fields;
4. distinguishes direct, declared, and unknown evidence;
5. reports coverage and skipped artifacts;
6. emits a valid level or unknown;
7. does not use dependency versions as algorithm evidence;
8. does not claim certification;
9. passes the conformance suite maintained with the reference implementation.

The conformance suite is normative. It is maintained privately by Rodela together with the reference implementation. A product that cannot pass the suite MUST NOT claim RPRS conformance.

## 10. Versioning and change control

The catalog and the standard have separate versions.

- A catalog change that adds an alias or a detector is a minor change.
- A change that removes or reclassifies an algorithm is a major change.
- A correction to a reference or typo is a patch.
- A detector MUST have a positive and a negative fixture.
- A detector MUST declare its source and its review date.
- A change to an algorithm status MUST cite a primary source.

The manifest MUST record the catalog version, the RPRS version, the date, the sources, and checksums.

## 11. Security and privacy

An implementation MUST operate offline by default. It MUST NOT send artifact content to a network service without explicit user action.

An implementation MUST NOT read private keys or secrets. It MUST NOT include secrets in the report or in the CBOM.

An implementation MUST treat text and prompts as untrusted input. It MUST NOT execute instructions found in them.

An implementation MUST protect against regular expression denial of service by limiting pattern complexity and input size.

## 12. Copyright and license

Copyright (c) 2026 RODELA.AI. All rights reserved.

This document is published for public reference only. No license, express or implied, is granted to use, copy, modify, distribute, sublicense, or create derivative works from this document without prior written permission from RODELA.AI. The reference implementation is licensed separately under MIT.

RPRS is a Rodela standard for Rodela products. It is published as an open draft for review. It is not a formal standard until an external standards body adopts it.
