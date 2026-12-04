<!-- Copyright (c) 2026 OpenAgenet contributors -->
<!--
Initial author: JINLIANG XU
Email: jlxufly@gmail.com
-->

# `did:oan` Method Specification

## Status of This Document

Status: Draft

This document specifies the `did:oan` DID method. It is intended to be read
together with the [W3C DID Core Recommendation](https://www.w3.org/TR/did-core/)
and the [DID Resolution specification](https://w3c-ccg.github.io/did-resolution/).

The latest version of this document is available from the
[OAN public documents repository](https://github.com/OpenAgenet/oan-public-docs/tree/main/did-oan-specs).

This revision adds three independent cryptographic configurations: Ed25519,
SM2/SM3, and ML-DSA-44. Existing conforming Ed25519 DID Documents remain
conforming. Existing SM2/SM3 DID Documents that satisfy the compatibility rules
in Sections 5, 10, and 11 remain valid. No existing DID subject is required to
re-register or change its identifier.

The Ed25519 configuration remains the deployed compatibility baseline. The
SM2/SM3 and ML-DSA-44 configurations in this revision are draft additions. This
document MUST NOT be identified as the current interoperable specification
until the required Rust, TypeScript, and resolver test vectors in Section 16.9
have passed. Draft status does not change the validity of DID Documents that
conformed to an earlier published version.

## Intellectual Property and License Notice

This specification is made publicly available by the OpenAgenet contributors.

Copyright (c) 2026 OpenAgenet contributors.

This document is licensed under the Creative Commons Attribution 4.0
International License (CC BY 4.0):

https://creativecommons.org/licenses/by/4.0/

Code fragments, examples, and machine-readable artifacts in this specification,
if any, are licensed under the Apache License 2.0 unless otherwise stated.

## 1. Introduction

`did:oan` is a decentralized identifier method for OpenAgenet (OAN). It is
designed to identify resources in an Agent ecosystem and to provide DID
Documents that applications can use for description, service binding,
authentication, and verifiable references.

This specification does not define the OAN registration API, bulletin or
governance contract, CDN protocol, Discovery query language, VC profile, or
node deployment procedure. Those systems MAY provide evidence used during DID
processing. They MUST NOT change the identifier syntax or DID Core processing
rules defined here.

A `did:oan` DID subject MAY represent:

- an Agent Service;
- a Skill;
- an MCP Server;
- a Tool / API;
- an OAN infrastructure node such as Root, Registrar, Discovery, or a
  third-party VC issuer;
- or another OAN-governed resource type defined by a future OAN profile.

The method applies a common identifier and DID document model to these subject
types.

An OAN DID Document expresses verification material, controller relationships,
service bindings, and a basic semantic description of the subject. Larger payloads
MAY be referenced as hashed manifests, downloads, or service-hosted files, but
the DID Document SHOULD contain sufficient semantic information for applications
to index or match the resource.

## 2. Design Goals

The `did:oan` method is designed to satisfy the following goals:

1. Identify OAN Agent ecosystem resources in a decentralized and globally unique
   way.
2. Support Agent Service, Skill, MCP Server, Tool / API, and infrastructure-node
   subjects in one DID method.
3. Support authentication, assertion, recovery, and delegated control
   relationships.
4. Support semantic discovery directly from DID Documents through structured
   descriptions, capability tags, examples, and service bindings.
5. Support service, manifest, download, and invocation endpoint discovery.
6. Support address identification across chains, domains, accounts,
   communication systems, or deployment environments.
7. Support optional large-model fingerprint bindings for AI-related subjects.
8. Support OAN-specific lifecycle and authorization references while remaining
   compatible with DID Core processing.
9. Support Ed25519, SM2/SM3, and ML-DSA-44 as independent cryptographic
   configurations without changing the `did:oan` identifier syntax. Each proof
   uses exactly one configuration; this method does not define a hybrid or
   composite signature mode.

## 3. Method-Specific Semantics

`did:oan` defines OAN semantics that are not required by general-purpose DID
methods:

1. **Agent ecosystem resource identity**
   OAN identifies Agents, Skills, MCP Servers, Tool APIs, and infrastructure
   nodes that participate in trusted Agent interconnection.

2. **Native semantic discovery**
   OAN Discovery nodes need structured descriptions, capability tags, use-case
   examples, and protocol bindings in a consistent DID Document shape.

3. **Protocol-agnostic interaction support**
   OAN resources use MCP, A2A, AIP, HTTP APIs, RPC, and other interaction
   protocols. The DID method identifies and authenticates the resource without
   replacing those protocols.

4. **Delegation and controller semantics**
   A person, organization, developer team, Agent operator, or infrastructure
   operator can control a resource. The DID Document expresses controller keys,
   delegation chains, recovery authority, and VC-backed authorization evidence.

5. **Service and address bindings**
   OAN resources need service, routing, manifest, download, account, domain, and
   network bindings that can be verified and indexed.

6. **Lifecycle and authorization references**
   OAN applications need a method-level place for lifecycle hints,
   authorization-state references, package hashes, and policy references.

If these properties were left entirely to application-specific conventions,
different OAN implementations could interpret them inconsistently.

## 4. Conformance

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **NOT RECOMMENDED**, **MAY**, and
**OPTIONAL** in this document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

This specification conforms to the W3C DID Core data model and terminology.
Where this method introduces additional properties, those properties are
method-specific extensions and MUST NOT invalidate DID Core processing
expectations. The method-specific rules in this document apply only to
`did:oan` identifiers and DID Documents; an application or governance system
MAY impose additional rules without changing method conformance.

For the purposes of DID method conformance, this specification defines:

- the method name;
- the method-specific identifier syntax;
- identifier generation and uniqueness expectations;
- DID Document requirements and method-specific extensions;
- the abstract meaning and authorization requirements of creation, resolution,
  update, recovery, suspension, authorization-revocation, and deactivation;
- DID resolution output expectations;
- and security and privacy considerations for the method.

Conforming implementations MUST apply the identifier grammar, case handling,
DID Document constraints, resolution metadata semantics, lifecycle rules, and
error behavior defined in this specification. OAN applications MAY impose
additional authorization or policy checks. Such checks do not alter method
conformance.

A conforming resolver MUST parse and preserve the three cryptographic
configurations defined in Sections 10 and 11. A resolver that verifies DID
Document proofs MUST support all three. A cryptographic verifier MUST reject an
unsupported configuration and MUST NOT retry verification with another
algorithm. A DID controller MAY use any one of the three configurations for a
proof and is not required to publish all three. An application MAY require a
specific configuration for an operation. Failure to meet that requirement does
not change the DID's registration, lifecycle, or resolution status.

## 5. Representations

The primary DID Document representation defined by this specification is
JSON-LD.

When a `did:oan` DID Document is represented as JSON-LD, it MUST include
`@context` and `id`. The first two context entries MUST occur exactly once and
in this order:

```json
[
  "https://www.w3.org/ns/did/v1",
  "https://openagenet.xyz/did-oan-specs/v1"
]
```

The document MUST additionally include the context entries required by every
verification method or proof that it actually contains. Only the following
ordered additions are defined by this specification:

| Configuration used by the document | Additional context entries, in order |
| --- | --- |
| Ed25519 | `https://w3id.org/security/suites/ed25519-2020/v1` |
| SM2/SM3 | none; its method-specific terms are defined by the OAN context |
| ML-DSA-44 | `https://w3id.org/security/data-integrity/v2`, then `https://w3id.org/security/multikey/v1` |

When more than one configuration occurs in one document, the additions MUST
follow the table order: Ed25519 first, followed by the ML-DSA-44 entries. Each
entry MUST occur at most once. A document MUST NOT include a cryptographic
context solely to imply support for a configuration that it does not use, and
MUST NOT contain other context entries unless a later version of this method
specification explicitly defines them.

The three-entry Ed25519 context array defined by earlier versions of this
specification remains conforming. The OAN method context is
`https://openagenet.xyz/did-oan-specs/v1`. It defines the OAN properties and
the SM2/SM3 terms used by this specification. Meanings assigned by this
versioned context MUST remain stable. If the context cannot be loaded, a
processor MUST NOT assign local meanings to unknown terms. Production
processors SHOULD use an integrity-checked local copy or a context loader with
equivalent controls.

Before publishing a new SM2/SM3 DID Document, a deployment MUST ensure that the
versioned OAN context defines `SM2VerificationKey2020` and
`SM2Signature2020` as specified here. Local or differently versioned
definitions do not satisfy this requirement.

An SM2/SM3 DID Document accepted into authoritative OAN storage before this
revision MAY retain the former three-entry Ed25519 context array if it uses the
compatibility proof defined in Section 11. New and updated SM2/SM3 DID
Documents MUST use the context rules above.
Within the OAN method context, `externalIdentifiers` is defined as an array of
objects whose nested `id` property is an `xsd:string`. This local definition
applies only inside an external-identifier object; it does not override the
DID Core meaning of top-level or other global `id` properties.

Implementations MAY support additional compatible representations as long as
DID Core processing expectations remain satisfied and the method-specific
meaning of the document is preserved.

OAN-specific properties such as `oanMetadata`, `resourceDescription`,
`protocolBindings`, `implementationLinks`, `addressBindings`,
`delegationChain`, `credentialRequirements`, `packageInfo`, and
`modelFingerprints` are method extensions. JSON-LD processors MUST either use
the OAN method context or otherwise process these properties in a way that does
not conflict with DID Core terms.

The method does not require JSON-LD framing, a particular HTTP API, a particular
storage system, or a particular key-management service. A resolver MUST
preserve the meaning of the DID Document when returning another supported
representation.

## 6. Method Name

The name string that identifies this DID method is:

```text
oan
```

A DID produced by this method MUST begin with the lowercase prefix:

```text
did:oan
```

## 7. Applicability

`did:oan` is intended for Agent ecosystem systems, trusted Agent
interconnection, and cross-domain digital systems where:

- Agent Services, Skills, MCP Servers, and Tool APIs need stable identity;
- semantic discovery is performed over capability descriptions and tags;
- service, manifest, and download endpoints are discovered from verified data;
- a resource can have multiple public keys or controllers;
- requesters and providers can mutually verify DID material, VC evidence, and
  signatures before download or invocation;
- and OAN infrastructure nodes need verifiable lifecycle and authorization
  state.

## 8. `did:oan` Identifier Syntax

### 8.1 General Structure

The method-specific identifier consists of two parts:

1. a five-character `routing-code`; and
2. a 32-character `suffix-code`.

`routing-code` is a Base58 routing hint for the direct authorization or
issuance source of the identifier. It does not encode subject category,
application domain, authorization domain, trust level, lifecycle state, security
status, or current authorization. Subject and resource classification is
expressed by the DID Document.

The general DID form is:

```text
did:oan:<routing-code>:<suffix-code>
```

Example:

```text
did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz
```

In the example:

- `2Xr85` is the routing hint for the direct authorization or issuance source;
- the suffix is the subject-specific identifier material.

### 8.2 Subject Category Codes

Subject categories are no longer encoded in the DID string. The following
values remain available as DID Document `oanMetadata.subjectType` and
`oanMetadata.resourceType` values:

| Value | Subject category | Recommended `subjectType` |
| --- | --- | --- |
| `agent_instance` | Runtime Agent instance | `agent_instance` |
| `agent_product` | Agent product or packaged Agent form | `agent_product` |
| `agent_service` | Agent Service or Agent subject | `agent_service` |
| `skill` | Skill | `skill` |
| `mcp_server` | MCP Server | `mcp_server` |
| `tool_api` | Tool / API | `tool_api` |
| `infrastructure_node` | OAN infrastructure node | `infrastructure_node` |
| `root_node` | OAN Root node | `root_node` |
| `registrar_node` | OAN Registrar node | `registrar_node` |
| `discovery_node` | OAN Discovery node | `discovery_node` |
| `cdn_node` | OAN CDN or publication node | `cdn_node` |
| `vc_issuer_node` | OAN-governed VC issuer node | `vc_issuer_node` |
| `controller` | Self-controlled person, organization, team, or other controller subject | `controller` |
| `organization` | Organization or operator subject | `organization` |
| `developer` | Developer or individual operator subject | `developer` |
| `unspecified` | Other or not-yet-classified subject | `unspecified` |

The values in this table are the initial OAN enumeration. A future OAN
specification MAY extend the enumeration;
such an extension MUST NOT change the meaning of `routing-code` or `suffix-code`.

The `controller`/`controller` combination identifies a generic self-controlled
controller subject. It does not classify whether the controller is a person,
organization, team, or another kind of entity; that distinction, if needed,
belongs in application metadata or an external profile.

### 8.3 ABNF

```abnf
oan-did = "did:oan:" routing-code ":" suffix-code
routing-code = 5(base58-char)
suffix-code = 32(base58-char)
base58-char = %x31-39 / %x41-48 / %x4A-4E / %x50-5A /
              %x61-6B / %x6D-7A
```

Interpretation:

- `routing-code` is a five-character method-level routing segment.
- `suffix-code` is the primary method-specific identifier suffix. It is a fixed
  32-character string using the Bitcoin Base58 alphabet:
  `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz`.

The `did:oan` method name is lowercase and MUST be serialized as `oan`.
Both `routing-code` and `suffix-code` are case-sensitive and MUST NOT be
case-normalized. Resolvers MUST NOT infer a resource type, authorization domain,
role, trust level, or security status from either segment.

Two `did:oan` identifiers are equivalent only when their canonical serialized
forms are identical after method-name normalization. Implementations MUST NOT
treat identifiers with different routing-code or suffix-code casing as
equivalent.

The canonical textual length of a `did:oan` DID is 46 characters:

```text
8 characters for "did:oan:" + 5 characters for routing-code + 1 colon + 32 suffix-code characters
```

This grammar defines only the method-specific identifier. DID URLs may append
the DID Core path, query, and fragment components; those components are not
part of the routing-code or suffix-code and MUST NOT be included when checking
the 46-character method-specific DID length.

The routing hint follows the authorization layer that directly issues the DID:

- a Root DID uses a routing-code selected under the Root method rules;
- a Registrar, Discovery, CDN, or third-party VC issuer DID
  uses the first five Base58 characters of the authorizing Root DID's
  suffix-code;
- a resource DID uses the first five Base58 characters of the authorizing
  Registrar DID's suffix-code.

The same routing-code MAY occur at different authorization layers. It is not a
cross-layer namespace or a uniqueness key. Within one authorization layer, the
authorizing Root or Registrar SHOULD ensure that active infrastructure
suffix-code prefixes do not collide. Resource issuers MAY apply a different
policy for resource suffixes; this method does not require resource prefix
uniqueness. These same-layer checks are issuance rules enforced by the
authorizing service, not DID resolution rules. Governance contracts and
resolvers MUST NOT infer authorization from routing-code or perform additional
cross-layer collision checks.

### 8.4 Identifier Generation

The OAN identifier generation process is:

1. Determine the routing-code from the direct authorization source according to
   the applicable authorization layer.
2. Generate or derive suffix material with at least 160 bits of entropy or
   collision-resistant identifier material. The RECOMMENDED generation method
   is to sample 32 characters uniformly from the Base58 alphabet using a
   cryptographically secure random number generator and rejection sampling.
3. For deterministic generation, derive a byte stream from a domain-separated
   hash or extendable-output function over stable controller material, such as:

   ```text
   OAN-DID-SUFFIX || routing-code || canonical-controller-public-key || optional-nonce
   ```

   The byte stream MUST then be mapped to the Base58 alphabet without modulo
   bias, for example by rejection sampling, until 32 suffix characters are
   produced.
4. Concatenate `did:oan:`, the routing-code, `:`, and the 32-character suffix-code.
5. Submit the DID for creation or registration. If the canonical DID already
   exists, the creation operation MUST fail and the generator MUST use a new
   nonce or new random material.

The suffix MUST NOT encode the current cryptographic algorithm, service
endpoint, resource name, package hash, or mutable metadata. Cryptographic
algorithm information belongs in DID Core verification methods, and mutable
resource information belongs in the DID Document or DID document metadata.
The suffix has no `e`, `z`, multicodec, multibase, or other algorithm marker
prefix. Any leading character in the 32-character suffix is ordinary Base58
identifier material and MUST NOT be interpreted as a cryptographic-suite
selector.

The DID itself is immutable. Lifecycle changes affect the DID Document and
associated metadata, not the DID string.

The generated DID MUST be unique within the `did:oan` method. A registrar or
creation service MUST reject creation if the canonical DID already exists.
When locally generated suffixes are used before registration, the generator
SHOULD use cryptographically strong randomness, a public-key-derived identifier,
or another collision-resistant process approved by the deployment.

## 9. Method-Specific Characteristics

The distinctive characteristics of `did:oan` are:

1. **Resource-centric Agent ecosystem identity**
   The DID subject may be an Agent Service, Skill, MCP Server, Tool / API,
   infrastructure node, or other OAN-governed resource.

2. **Native semantic description**
   DID Documents SHOULD expose structured capability description, tags, examples,
   scenario information, and protocol bindings for discovery.

3. **Service and manifest discovery**
   DID Documents MAY expose invocation endpoints, MCP endpoints, API endpoints,
   manifest endpoints, download endpoints, resolver endpoints, and routing
   endpoints.

4. **Address-aware identity bindings**
   DID Documents MAY expose address information associated with chains,
   networks, accounts, domains, communication endpoints, or service systems.

5. **Delegation-chain awareness**
   DID Documents MAY expose delegated authority relationships and related
   delegation proofs.

6. **Recovery-aware control model**
   The method supports explicit recovery authority distinct from day-to-day
   authentication.

7. **Model-fingerprint-aware bindings**
   DID Documents MAY expose model fingerprint information when the subject is an
   AI system, model-backed Agent Service, or AI-related resource.

8. **OAN lifecycle and authorization references**
   DID Documents MAY include lifecycle hints, authorization references, package
   hashes, and policy references. Such fields are declarations or references;
   authoritative status MUST be established by the applicable external
   authorization system.

   When a DID Document or an associated VC includes a `credentialStatus`
   reference, that reference identifies the status service operated or designated
   by the VC issuer. A status value embedded in a VC is a signing-time or
   cache-time assertion and MUST NOT be treated as the current status without
   querying that issuer status service. The `did:oan` method does not define one
   global VC-status service: a Root, Registrar, or third-party VC issuer MAY
   expose its own read-only status endpoint for credentials that it issued.
   The endpoint SHOULD be publicly readable and SHOULD expose the credential ID,
   issuer DID, subject DID, current status, observation time, and any version or
   event reference needed to interpret the response.

   Other systems MAY maintain independent status observations, but those
   observations are outside the `did:oan` method. They MUST NOT be represented
   as the issuer's status response unless the issuer explicitly adopts and
   operates that service. Consumers SHOULD keep an issuer status response
   distinct from any independent application or deployment observation.

## 10. DID Document Requirements

### 10.1 Core DID Requirements

A conforming `did:oan` DID Document MUST satisfy DID Core requirements. In
particular, a valid representation MUST include:

- `@context`
- `id`
- a top-level `controller` relationship;
- at least one applicable verification method;
- at least one `authentication` relationship containing an applicable
  verification method;
- at least one `assertionMethod` relationship containing an applicable
  verification method; and
- a top-level `proof` for a published DID Document.

For a self-controlled DID, the top-level `controller` MUST be the document's
own `id`. For a DID controlled by another subject, the top-level `controller`
MUST identify that external controller DID. This is an OAN method requirement
for published `did:oan` documents and is stricter than the minimum needed by
DID Core for some self-controlled documents.

The `id` value MUST be the canonical `did:oan` DID that identifies the DID
subject. A DID Document MUST NOT use OAN method-specific metadata to override
the DID Core meaning of `id`, `controller`, `verificationMethod`,
`authentication`, `assertionMethod`, `keyAgreement`, `capabilityInvocation`,
`capabilityDelegation`, `service`, or `alsoKnownAs`.

When the top-level `controller` is a different DID, that controller DID SHOULD
resolve to a DID Document whose `controller` is itself and whose verification
relationships expose the public key used for controller authorization. The
controlled document's own DID proof and the external controller's authorization
proof are separate proofs:

1. the DID Document proof MUST be signed with a verification method controlled
   by the subject DID, referenced by that proof, and authorized for
   `assertionMethod`; and
2. a controller authorization proof, when required by an application or
   issuance workflow, MUST be signed with the external controller DID's
   verification method and MUST bind the controller, subject DID, signed
   document or document hash, purpose, and any applicable scope.

The controller DID and its document are separate from any registration or
authorization credential. A controller authorization proof MUST NOT be
substituted for the DID Document proof.

The document MAY also include standard DID Core properties such as:

- `controller`
- `verificationMethod`
- `authentication`
- `assertionMethod`
- `keyAgreement`
- `capabilityInvocation`
- `capabilityDelegation`
- `service`
- `alsoKnownAs`

### 10.2 OAN Method-Specific Object

A conforming `did:oan` DID Document SHOULD include a method-specific object
named `oanMetadata`.

The `oanMetadata` object is the primary place for OAN method-specific identity,
resource, semantic description, address, delegation, routing, package,
lifecycle, and governance semantics.

`oanMetadata` is not a DID Core controller object. It MUST NOT be used as a
substitute for DID Core controller relationships, verification relationships, or
service definitions. Where both DID Core properties and `oanMetadata` describe
related information, relying parties MUST use DID Core properties for DID Core
processing and MAY use `oanMetadata` for OAN discovery, policy, and
application-specific interpretation.

### 10.3 `oanMetadata` Properties

The `oanMetadata` object MAY contain:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subjectType` | string | Recommended | Subject type, such as `agent_service`, `skill`, `mcp_server`, `tool_api`, `infrastructure_node`, `controller`, `organization`, or `developer`. |
| `resourceType` | string | Recommended | Resource type used for OAN discovery and indexing. For the four initial product forms, use `agent_service`, `skill`, `mcp_server`, or `tool_api`; a self-controlled generic controller uses `controller`. |
| `identityType` | string | Optional | Deployment-specific identity classification. |
| `controllerDid` | string | Optional | DID of the subject that controls, operates, or publishes this resource when different from `id` or DID Core `controller`. |
| `publisherDid` | string | Optional | DID of the resource publisher. |
| `issuerDid` | string | Optional | DID of a VC issuer or authorization issuer relevant to the resource. |
| `externalIdentifiers` | array | Optional | Controller-signed declarations that associate the subject with identifiers outside the `did:oan` method. |
| `ttl` | integer | Optional | Resolver or cache hint in seconds. |
| `recovery` | array of string | Optional | Verification method IDs or DID URLs authorized for recovery. |
| `resourceDescription` | object | Recommended | Native semantic resource description used by OAN Discovery. |
| `agentDescription` | object | Optional | Agent-oriented semantic description. For `agent_service` subjects, this MAY mirror or specialize `resourceDescription`, but `resourceDescription` is the primary cross-resource description field. |
| `capabilityTags` | array of string | Optional | Capability labels used for semantic discovery, matching, and ranking. They are not authorization domains. |
| `authorizedDomains` | array of string | Optional | Typed authorization-domain declaration for the DID subject. `[]` means no declared domain and `["*"]` means all domains. The meaning and enforcement of domain authorization are defined by an external OAN authorization system, not by DID resolution. |
| `protocolBindings` | array | Optional | Protocol bindings such as MCP, A2A, AIP, HTTP, RPC, or custom protocols. |
| `implementationLinks` | array | Optional | Links between Skills and implementing Agent Services, MCP Servers, or Tool APIs. |
| `addressBindings` | array | Optional | Address or endpoint identification records. |
| `delegationChain` | array | Optional | Delegation records relevant to control or scoped capability. |
| `credentialRequirements` | array | Optional | VC or credential requirements for download, invocation, update, or session setup. |
| `packageInfo` | object | Optional | Manifest, download, content hash, and version metadata for the resource. |
| `modelFingerprints` | array | Optional | Large-model fingerprint bindings for AI-related subjects. |
| `servicePolicy` | string | Optional | Service-discovery, routing, or access policy label. |
| `networkScope` | string | Optional | Network, ecosystem, or domain scope label. |
| `lifecycleState` | string | Optional | Local lifecycle hint such as `draft`, `active`, `suspended`, `revoked`, or `deactivated`. |

`subjectType` and `resourceType` SHOULD be aligned unless a deployment has a
clear reason to distinguish identity category from resource category.
Subject and resource type values are document data; they are not derived from
`routing-code` or `suffix-code`. A document MUST NOT use either identifier
segment as a substitute for `subjectType`, `resourceType`, or infrastructure
role authorization.

For a conforming `did:oan` DID Document that is published for use, the
top-level `proof` is required. The proof rules are defined in Section 11. This
requirement does not define a registration API, governance transport, or
authorization workflow.

`controllerDid` and `publisherDid` are OAN metadata relationship fields. They
MUST NOT be treated as DID Core controller relationships by themselves. When
these fields are used as authority claims, the application processing the claim
MUST obtain independent proof that binds the controller, subject, signed
document, purpose, and verification method. A publisher or controller DID has
authority over the resource only when that authority is established by DID Core
`controller`, a valid verification relationship, or independently verifiable
authorization evidence.

Each `externalIdentifiers` item MUST contain a non-empty `id` string identifying
the subject in an external system. The value is an external system's native
identifier, not a JSON-LD node identifier and not a DID URL; for example,
`devil109/n8n-workflows` or `6747420043` are valid values. The OAN JSON-LD context
defines this nested `id` as a string and does not apply the DID Core global
`id: @id` meaning inside this object. The value MUST NOT be a `did:oan`
identifier. An optional `resolutionServiceEndpoint` MUST be an absolute URI
without credentials; `file:`, `data:`, and `javascript:` endpoints are
forbidden. Uniqueness is evaluated on the pair
(`resolutionServiceEndpoint`, `id`), so the same native identifier MAY occur
under different external namespaces. A document MUST contain no more than 8
items, each `id` MUST be at most 512 characters, each endpoint at most 1024
characters, and the serialized array at most 8192 bytes. These values are
controller-signed declarations, not verified external facts. Consumers MUST
NOT treat the presence of a resolution endpoint as verification of an external
identifier, and SHOULD NOT resolve that endpoint during DID method processing.

The following examples illustrate external identifiers from two widely used
identification schemes: an Industrial Internet identifier and an Object
Identifier (OID), respectively. The endpoints are illustrative lookup-service
URIs; their inclusion does not establish that the identifiers are registered or
bound to the DID subject.

```json
{
  "externalIdentifiers": [
    {
      "id": "88.111.1/100000234567AB11AAAAALB",
      "resolutionServiceEndpoint": "https://www.idcode.org.cn"
    },
    {
      "id": "1.2.840.113549.1.1.1",
      "resolutionServiceEndpoint": "https://oidref.com"
    }
  ]
}
```

The top-level `proof` MUST use the proof structure in Section 11 and cover the
complete DID Document according to the selected Ed25519, SM2/SM3, or ML-DSA-44
configuration. Implementations MUST regenerate the proof whenever any signed
field changes. Any additional operation-authorization evidence is outside the
DID method and MUST NOT be confused with the DID Document proof.

### 10.4 Resource Description

`resourceDescription` is the primary semantic description object for OAN
Discovery. It SHOULD be present for Agent Service, Skill, MCP Server, and
Tool / API subjects.

The object MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `name` | string | Human-readable resource name. |
| `description` | string | Narrative description of the resource. |
| `capabilityDescription` | string | Capability-focused description. |
| `capabilityTags` | array of string | Capability labels or phrases used as discovery signals. |
| `useCaseExamples` | array of string | Example scenarios or user requests. |
| `inputSchema` | object or string | Inline input schema or schema reference. |
| `outputSchema` | object or string | Inline output schema or schema reference. |
| `examples` | array | Example prompts, invocations, requests, or outputs. |
| `audience` | string or array | Intended users, systems, or domains. |
| `domain` | string or array | Domain labels such as finance, legal, industrial, healthcare, or education. |
| `language` | string or array | Supported natural languages when relevant. |
| `version` | string | Resource description version. |

The description is intended for discovery, routing, and interoperability. It
MUST NOT be treated as a substitute for cryptographic controller information,
package hash verification, VC verification, or executable access policy.

### 10.5 Subject-Type Profiles

#### 10.5.1 Agent Service

For an Agent Service DID Document:

- `subjectType` SHOULD be `agent_service`;
- `resourceType` SHOULD be `agent_service`;
- `resourceDescription` SHOULD describe the Agent's capabilities;
- `service` SHOULD include one or more invocation, messaging, A2A, AIP, or
  custom Agent service endpoints;
- `protocolBindings` SHOULD describe supported interaction protocols;
- `modelFingerprints` MAY be present for model-backed Agents.

#### 10.5.2 Skill

For a Skill DID Document:

- `subjectType` SHOULD be `skill`;
- `resourceType` SHOULD be `skill`;
- `resourceDescription` SHOULD describe what the Skill can do, its input/output
  expectations, use cases, and examples;
- `packageInfo` or `service` MAY expose a Skill manifest or download endpoint;
- `implementationLinks` SHOULD link the Skill to implementing Agent Services,
  MCP Servers, or Tool APIs when known.

A Skill is a capability resource. It MAY be discovered independently, but actual
execution usually resolves to an implementation resource.

#### 10.5.3 MCP Server

For an MCP Server DID Document:

- `subjectType` SHOULD be `mcp_server`;
- `resourceType` SHOULD be `mcp_server`;
- `service` SHOULD include the MCP endpoint and transport information;
- `protocolBindings` SHOULD include an MCP binding;
- `resourceDescription` SHOULD summarize exposed tools, resources, prompts, and
  use cases.

#### 10.5.4 Tool / API

For a Tool / API DID Document:

- `subjectType` SHOULD be `tool_api`;
- `resourceType` SHOULD be `tool_api`;
- `service` SHOULD include API, RPC, or function endpoint information;
- `resourceDescription` SHOULD describe API purpose, schema, examples, and
  capability tags;
- `credentialRequirements` MAY describe access credentials required before
  invocation.

#### 10.5.5 Infrastructure Node

For an OAN infrastructure node DID Document:

- `subjectType` SHOULD be `infrastructure_node`;
- `service` SHOULD include operational endpoints where public discovery is
  appropriate;
- `lifecycleState` MAY provide a local hint, but authoritative authorization is
  determined by the applicable external authorization system. The DID's
  `routing-code` is only a routing hint and MUST NOT be used as a substitute
  for that evidence.

Infrastructure role and authorization MUST be expressed through the DID
Document's subject/resource data, DID Core relationships, and external
authorization evidence. This method does not define a `nodeRole` property.

### 10.6 Protocol Bindings

Each `protocolBindings` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Binding identifier. |
| `protocol` | string | Protocol label, such as `mcp`, `a2a`, `aip`, `https`, `rpc`, or `custom`. |
| `version` | string | Protocol or interface version, not the resource package version. |
| `transport` | string | Transport, such as `http`, `sse`, `websocket`, `stdio`, or `grpc`. |
| `serviceRef` | string | DID URL of the related service entry. |
| `schemaRef` | string | Schema, OpenAPI, MCP manifest, or other interface reference. |
| `auth` | string or array | Authentication mode or required OAN credential profile. |
| `summary` | string or object | Human-readable or structured protocol summary. |

### 10.7 Implementation Links

Each `implementationLinks` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Link identifier. |
| `relation` | string | Relation such as `implemented_by`, `exposed_by`, `invokes`, `depends_on`, or `replaces`. |
| `targetDid` | string | DID of the target resource. |
| `targetService` | string | Optional DID URL of a target service. |
| `versionConstraint` | string | Optional version constraint. |
| `description` | string | Optional description of the implementation relation. |

### 10.8 Credential Requirements

Each `credentialRequirements` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Requirement identifier. |
| `purpose` | string | Purpose such as `download`, `invoke`, `update`, `session`, or `publish`. |
| `credentialType` | string | Required VC or credential type. |
| `issuer` | string or array | Accepted issuer DID or issuer set. |
| `scope` | string or array | Required scope or claim. |
| `presentationMode` | string | Presentation style, such as `vp`, `signed-envelope`, or deployment-defined value. |
| `required` | boolean | Whether the credential is mandatory. |

These requirements allow a resource provider to require the requester to present
VC evidence before downloading a Skill file, invoking an MCP Server, calling a
Tool API, or establishing a session. The same model also supports mutual
verification between two Agent Services.

### 10.9 Package Information

`packageInfo` MAY contain manifest, download, hash, and version information:

| Property | Type | Description |
| --- | --- | --- |
| `manifestUrl` | string | URL for a manifest or package metadata file. |
| `downloadUrl` | string | URL for a downloadable file or package. |
| `packageHash` | string | Hash of the package, including an explicit algorithm identifier. |
| `metadataHash` | string | Hash of the metadata, including an explicit algorithm identifier. |
| `version` | string | Resource package version. |
| `versionScheme` | string | Version scheme, such as `semver`, `date`, `sequence`, or deployment-defined value. |
| `previousVersion` | string | Previous package version for this resource DID, if any. |
| `releaseNotesUrl` | string | Optional release notes reference. |
| `createdAt` | string | RFC 3339 package creation timestamp. |
| `updatedAt` | string | RFC 3339 package update timestamp. |
| `expiresAt` | string | Optional RFC 3339 package expiration timestamp. |

Applications MAY return user-facing artifact references declared in the DID
Document or resource metadata. The referenced artifacts may be hosted by
providers, public code repositories, object stores, institutional artifact
servers, or deployment-specific hosting channels. Discovery nodes are
not required or expected by this method to host, cache, proxy, or serve
DID Document-external artifacts. This method does not require any particular
discovery, distribution, CDN, caching, proxy, or artifact-hosting architecture.

Hash values in `packageInfo` SHOULD use an unambiguous algorithm-prefixed form,
such as `sha256:<hex>` or a deployment-defined multihash representation.
Registrars, Discovery nodes, and relying parties MUST NOT compare hash values
without knowing the hash algorithm and canonical byte representation being
hashed.

The fields listed in the `packageInfo` table are the method-defined package
metadata fields. An algorithm name is carried by the hash value itself (for
example, `sha256:<hex>`); `packageInfo` MUST NOT require a second
`hashAlgorithm` field to interpret `packageHash` or `metadataHash`.
`schemaUrl` is not a `packageInfo` field in this method. A schema reference
SHOULD be expressed through `resourceDescription`, `protocolBindings` (for
example, `schemaRef`), or another explicitly defined method extension.
References to a bulletin, governance transaction, or deployment-specific
publication record are likewise external application metadata and MUST NOT be
treated as required `did:oan` package fields.

The DID Document SHOULD contain discovery summaries and verifiable references
to manifests or packages rather than embedding complete Skill packages, API
specifications, or executable artifacts. Inline metadata is appropriate for
semantic discovery, but large or executable resource payloads SHOULD remain
external artifacts referenced by URL and hash.

### 10.10 Resource Versioning Semantics

`did:oan` separates resource identity from versioned release artifacts.

The DID identifies a stable resource subject. The DID string MUST NOT encode the
current resource version, package version, endpoint version, protocol version,
or release timestamp. Version changes affect the DID Document, DID document
metadata, resource package, or service metadata, not the DID string.

OAN distinguishes three version layers:

1. **Resource identity**
   The `did:oan` DID identifies the resource across normal releases.
2. **Resource package version**
   `oanMetadata.packageInfo.version` identifies a specific package or manifest
   release for the resource DID.
3. **Protocol or interface version**
   `oanMetadata.protocolBindings[*].version` and `service[*].version` identify
   the protocol, endpoint, or interface version used for interaction.

A new package version SHOULD be published when a resource changes its semantic
description, package payload, protocol binding, endpoint contract, credential
requirements, implementation links, or policy-relevant metadata.

An external package-integrity proof for a versioned resource SHOULD bind at least:

```text
resourceDid + resourceType + version + packageHash + metadataHash
```

The bound values SHOULD be taken from the canonical DID Document and
`oanMetadata.packageInfo` after applying the deployment's canonical JSON
serialization rules. The proof SHOULD identify the hash algorithms used for
`packageHash` and `metadataHash`. A verifier MUST reject a package proof if the
DID, resource type, version, package hash, metadata hash, or hash algorithm does
not match the resolved resource metadata. This package proof is separate from
the DID Document proof defined in Section 11.

The resource DID SHOULD remain stable across ordinary version upgrades,
including non-breaking capability updates, schema additions, endpoint
implementation updates, policy metadata changes, or Skill manifest revisions.

A new DID SHOULD be used when the resource subject changes in a way that would
confuse relying parties if represented as another version of the same resource,
such as a change of core resource identity, controller domain, trust boundary,
or primary product semantics.

Applications that provide package discovery MAY return the latest active package
version by default and MAY support historical-version queries. When a
historical version is returned, the response SHOULD make the version, package
hash, external authorization evidence, and lifecycle state explicit.
DID resolution returns the current DID Document state for the DID. Historical
package lookup is a Discovery, package registry, or deployment-specific
function unless a resolver explicitly supports version-aware resolution
metadata.

### 10.11 Address Bindings

Each `addressBindings` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier for the binding entry. |
| `addressType` | string | Address class, such as `wallet`, `domain`, `endpoint`, `account`, or deployment-defined type. |
| `network` | string | Network or namespace name. |
| `address` | string | The bound address value. |
| `controller` | string | DID or DID URL asserting control over the address. |
| `purpose` | string | Intended role, such as `payment`, `service`, `routing`, or `identity`. |

### 10.12 Delegation Chain

Each `delegationChain` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Delegation record identifier. |
| `delegator` | string | DID or DID URL of the delegator. |
| `delegate` | string | DID or DID URL of the delegate. |
| `capability` | string | Delegated capability label. |
| `scope` | string | Scope or constraint of the delegation. |
| `created` | string | RFC 3339 creation timestamp. |
| `expires` | string | RFC 3339 expiry timestamp, if any. |
| `proof` | object | Optional delegation proof container. |
| `revoked` | boolean | Optional revocation indicator. |

The delegation chain is a method extension for expressing authority routing and
MUST NOT be treated as a substitute for DID Core controller semantics.

### 10.13 Agent Description

`agentDescription` MAY be used by Agent Service subjects as an Agent-specific
semantic description. When present, it MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `capabilityDescription` | string | Narrative description of Agent capabilities. |
| `capabilityTags` | array of string | Capability labels or phrases. |
| `useCaseExamples` | array of string | Example application scenarios. |

For new DID Documents, `resourceDescription` is the preferred general semantic
description object. `agentDescription` MAY mirror or specialize it for Agent
Service subjects.

### 10.14 Model Fingerprints

Each `modelFingerprints` entry MAY contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Fingerprint entry identifier. |
| `modelProvider` | string | Model provider or operator label. |
| `modelName` | string | Model name. |
| `modelVersion` | string | Model or checkpoint version. |
| `fingerprint` | string | Model fingerprint value. |
| `fingerprintAlgorithm` | string | Fingerprint algorithm identifier. |
| `bindingPurpose` | string | Purpose, such as `agent-identity`, `attestation`, or `service-integrity`. |
| `created` | string | RFC 3339 creation timestamp. |

A model fingerprint is a method-specific identity binding for AI-related
subjects. It MUST NOT be treated as a replacement for controller keys or DID
Core authentication semantics.

### 10.15 Method-Specific `attributes`

`did:oan` MAY include an `attributes` array for application-facing descriptive
metadata.

Each attribute object MAY include:

| Property | Type | Description |
| --- | --- | --- |
| `key` | string | Attribute key. |
| `desc` | string | Human-readable description. |
| `encrypt` | integer | `0` for plaintext, `1` for encrypted or protected. |
| `format` | string | Data type such as `text`, `image`, `video`, `mixture`, or deployment-defined type. |
| `value` | string | Attribute value. |

`attributes` are method extensions for descriptive interoperability and MUST NOT
be treated as a substitute for core controller, resource description, address,
delegation, package, or fingerprint semantics.

### 10.16 Verification Methods

The DID Document SHOULD use DID Core `verificationMethod` rather than the legacy
`publicKey` property.

At least one verification method MUST be referenced from `authentication` and
at least one verification method MUST be referenced from `assertionMethod`,
unless the DID is permanently deactivated. For an active published document,
the verification method used by the document proof MUST be referenced by
`assertionMethod`. It SHOULD also be referenced by `authentication` when the
same key is intended for authentication. Existing documents whose
`DID#key-1` method occurs in both relationships remain conforming.

This specification defines the following independent verification-method
configurations:

| Configuration | Verification method `type` | Required public-key representation |
| --- | --- | --- |
| Ed25519 | `Ed25519VerificationKey2020` | `publicKeyMultibase`, or a JWK with `kty: "OKP"` and `crv: "Ed25519"` |
| SM2/SM3 | `SM2VerificationKey2020` | a JWK with `kty: "EC"`, `crv: "SM2"`, and 32-byte base64url `x` and `y`; or the OAN SM2 multibase representation described below |
| ML-DSA-44 | `Multikey` | `publicKeyMultibase` containing the ML-DSA-44 public-key multicodec followed by the raw public key |

A verification method MUST contain exactly one public-key representation. It
MUST NOT contain both `publicKeyJwk` and `publicKeyMultibase`. A public JWK MUST
NOT contain private members such as `d`. The method type and public-key
representation jointly identify the algorithm; key length alone does not.
Every verification method MUST contain a non-empty, document-unique DID URL in
`id`, a supported `type`, and a `controller` authorized by the document control
model.

An Ed25519 JWK `alg` member, when present, MUST be `"EdDSA"`;
`"Ed25519"` is not a valid JOSE algorithm value. The established Ed25519
multibase form and `#key-1` fragment remain valid; new documents MAY use a
descriptive, document-unique fragment such as `#key-ed25519`.
The Ed25519 public-key material extracted according to
`Ed25519VerificationKey2020` MUST be exactly 32 bytes; a representation-specific
prefix or algorithm identifier is not part of those 32 bytes.

The OAN SM2/SM3 multibase form is `z` followed by the base58-btc encoding of
the 65-byte uncompressed SEC1 point
`0x04 || X || Y`. This legacy OAN representation does not contain a multicodec
prefix. In the JWK form, `x` and `y` MUST use unpadded base64url and each MUST
decode to exactly 32 bytes; leading zero octets needed to preserve that width
MUST NOT be removed. The SM2 distinguished identifier MUST be
`1234567812345678`. The
`SM2VerificationKey2020` type and the associated proof rules are an OAN-defined
national-cryptography configuration, not a W3C cryptosuite.

For ML-DSA-44, `publicKeyMultibase` MUST use the base64url Multibase `u`
prefix. The decoded value consists of the unsigned-varint encoding of the
`mldsa-44-pub` multicodec (`0x1210`, encoded as `0x90 0x24`) followed by the
1312-byte raw public key. The encoded value is 1753 characters, including the
`u` prefix. Private-key multicodecs MUST NOT appear in a DID Document. A
verifier MUST decode the multicodec and require `mldsa-44-pub`; the generic
`Multikey` type does not by itself identify the algorithm.

A `verificationMethod` entry represents exactly one algorithm. A DID Document
MAY contain entries for multiple configurations, but a verifier MUST select
the entry referenced by the proof and MUST NOT combine keys into an implicit
hybrid signature.

Verification relationships determine permitted use. VC issuance and DID
Document proofs require `assertionMethod`; holder authentication and
interactive VP operations require `authentication`; capability invocation
requires `capabilityInvocation`; and DID continuity updates require an
authority recognized by the OAN control model. The presence of the same public
key in another relationship does not authorize that use.


### 10.17 Services

The DID Document MAY include service endpoints. For OAN deployments, service
entries commonly include:

- DID resolver or sub-resolver endpoints;
- Agent invocation endpoints;
- MCP Server endpoints;
- Tool / API endpoints;
- Skill manifest or download endpoints;
- messaging or communication endpoints;
- address-resolution services;
- package or metadata endpoints.

Recommended OAN service type labels include:

| Service type | Purpose |
| --- | --- |
| `OANAgentService` | Agent Service invocation, messaging, or task endpoint. |
| `OANMCPServer` | MCP Server endpoint. |
| `OANToolAPI` | Tool or API endpoint. |
| `OANSkillManifest` | Skill manifest or description endpoint. |
| `OANResourcePackage` | Resource manifest, metadata, or proof endpoint. |
| `DIDSubResolver` | DID sub-resolution or routing endpoint. |

If a service is intended to represent a resolution, routing, download, or
invocation service, it SHOULD include:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Service identifier. |
| `type` | string | Service type label. |
| `serviceEndpoint` | string or object | Service endpoint. |
| `version` | string | Optional endpoint, service, or interface version; this is distinct from `packageInfo.version`. |
| `protocol` | string or integer | Optional transport or protocol indicator. |
| `serverType` | string or integer | Optional deployment/server type indicator. |
| `port` | integer | Optional port value. |

## 11. DID Document Proof and Metadata

In DID Core, some information belongs in DID document metadata or DID resolution
metadata rather than in the DID Document body itself.

Accordingly, for `did:oan`:

- `created` SHOULD normally be expressed as DID document metadata;
- `updated` SHOULD normally be expressed as DID document metadata;
- `deactivated` MUST be expressed in DID document metadata when relevant;
- resolver status, processing status, or representation-level diagnostics
  SHOULD be expressed in DID resolution metadata.

`created` and `updated` SHOULD normally be expressed as DID document metadata.
For `did:oan`, a published DID Document MUST include a top-level `proof`
object. The proof covers the complete DID Document according to exactly one of
the cryptographic configurations below. A change to any signed field requires
regenerating the proof. Any additional operation-authorization evidence is
outside the DID method and MUST NOT be confused with the DID Document proof.

The top-level `proof` value MUST be a single object. Proof sets, proof chains,
and threshold proofs are not defined by this method. The proof MUST contain the
following non-empty properties:

| Property | Meaning |
| --- | --- |
| `type` | Proof type identifier. |
| `created` | RFC 3339 proof creation time. |
| `proofPurpose` | Proof purpose; the normal DID Document proof uses `assertionMethod`. |
| `verificationMethod` | DID URL of the signing verification method. |
| `proofValue` | Multibase-encoded proof value in the form required by the selected configuration. |

An ML-DSA-44 proof MUST additionally contain the non-empty lowercase
`cryptosuite` property. Ed25519 and SM2/SM3 proofs MUST NOT contain that
property.

A DID Document proof MUST NOT contain `challenge`, `domain`, or `nonce` because
verification cannot depend on out-of-band values. Operation authorization
proofs are separate from the top-level DID Document proof.

The `verificationMethod` MUST refer to a method in the current DID Document and
that method MUST be present in the `assertionMethod` relationship. The proof
type, cryptosuite field, verification-method type, public-key representation,
and `proofValue` encoding MUST form one of these exact combinations:

| Configuration | Proof fields | `proofValue` and processing |
| --- | --- | --- |
| Ed25519 | `type: "Ed25519Signature2020"`; omit `cryptosuite`, legacy `cryptoSuite`, `creator`, and `hashAlgorithm` | Use the Ed25519Signature2020 Data Integrity rules and the suite-defined multibase form, normally `z`-prefixed base58-btc. |
| SM2/SM3 | `type: "SM2Signature2020"`; omit `cryptosuite`, legacy `cryptoSuite`, `creator`, and `hashAlgorithm` | Remove the top-level `proof`, apply the OAN canonical JSON procedure below, and sign its UTF-8 bytes using SM2 with SM3 and the distinguished identifier below. The signature is the fixed-width 64-byte `r || s` form encoded as `z`-prefixed base58-btc, not ASN.1 DER. |
| ML-DSA-44 | `type: "DataIntegrityProof"`; `cryptosuite: "mldsa44-jcs-2024"`; omit legacy `cryptoSuite`, `creator`, and `hashAlgorithm` | Use the W3C Credentials Community Group `mldsa44-jcs-2024` processing rules. `proofValue` is the 2420-byte ML-DSA-44 signature encoded as unpadded base64url Multibase with prefix `u`, producing 3228 characters including the prefix. |

An implementation MAY accept the former OAN SM2/SM3 proof form for an existing
authoritative record if all of the following conditions hold:

- the authoritative record predates this revision and has not been rewritten;
- `type` is `SM2Signature2020`;
- `creator` and `verificationMethod` are both present and contain the same
  authorized verification-method DID URL;
- `cryptoSuite` is exactly `sm2-sm3`, or the historically serialized alias
  `Sm2Sm3`;
- `hashAlgorithm` is exactly `sm3`;
- and the public key, canonical signing bytes, distinguished identifier,
  signature encoding, and authorization relationship satisfy the SM2/SM3
  rules in this section.

New DID Documents and new document versions MUST NOT use this compatibility
form. The parser MUST select it from the complete proof shape before signature
verification and MUST NOT use it as a fallback after another proof form fails.
This exception does not apply to ML-DSA-44 or to other legacy fields.

To generate an ML-DSA-44 proof, an implementation MUST:

1. remove `proofValue` from the proof configuration;
2. remove the top-level `proof` from the unsecured document;
3. set the proof configuration `@context` to the unsecured document
   `@context`;
4. apply RFC 8785 JCS separately to the proof configuration and unsecured
   document;
5. hash each canonical value with SHA-256;
6. concatenate the proof-configuration digest and document digest, in that
   order; and
7. sign the resulting 64 bytes using FIPS 204 ML-DSA-44.

Verification MUST reproduce these steps. A proof produced from any other
signature input is not an `mldsa44-jcs-2024` proof.

JCS input MUST satisfy the I-JSON constraints used by the participating
implementations. Parsers MUST reject duplicate member names, non-finite
numbers, and integers that cannot be represented without loss. JCS does not
perform Unicode normalization; signers and verifiers MUST preserve array order
and string code points.

The SM2/SM3 distinguished identifier is the UTF-8 string
`1234567812345678`. Implementations MUST reject non-canonical input, signatures
that are not 64 bytes, DER-encoded signatures, method-type mismatches, and any
other distinguished identifier.

The OAN canonical JSON procedure for SM2/SM3 recursively serializes JSON
without insignificant whitespace. Arrays retain their order. Object members
are ordered lexicographically by name. Strings use JSON escaping without
Unicode normalization. Null, Boolean, and number values use their canonical
JSON tokens. Before signing, implementations MUST reject duplicate members,
non-finite numbers, and integers outside the common lossless range of the OAN
Rust and TypeScript implementations. This procedure is not identified as RFC
8785 unless its output satisfies RFC 8785.

Each DID Document proof uses exactly one configuration. Hybrid signatures,
composite signatures, and multiple-proof threshold policies are outside the
scope of this specification. Resource hashes such as `packageHash` and `metadataHash` are
independent content digests and MUST NOT be interpreted as proof-suite
declarations. A verifier MUST validate proof options, the referenced
verification method, authorization relationship, public-key encoding,
canonicalization, and signature before accepting the document.

After Multibase decoding, an Ed25519 or SM2/SM3 document signature MUST be
exactly 64 bytes and an ML-DSA-44 document signature MUST be exactly 2420
bytes. Decoders MUST reject invalid alphabets, padding where the selected
Multibase form forbids it, truncated values, trailing bytes, and non-canonical
encodings before performing signature verification.

The proof covers the complete DID Document except the target `proof` as
specified by the selected configuration. This includes `@context`,
`controller`, verification methods, verification relationships, services, and
method-specific metadata. A cryptographic configuration or verification method
selected from unsigned input MUST NOT override the signed document.

ML-DSA-44 uses SHAKE internally and SHA-256 in
`mldsa44-jcs-2024`. These algorithms do not change the `did:oan` identifier,
`routing-code`, resource and package hashes, metadata hashes, document-version
identifiers, or other stable OAN digests. Those values retain their existing
definitions unless a separate specification revises them.

## 12. State and Control Model

`did:oan` introduces method-specific control-state expectations.

Recognized states MAY include:

- `active`
- `suspended`
- `revoked`
- `deactivated`

Control semantics:

1. **active**
   The DID is active and can be resolved with current controller and service
   information.

2. **suspended**
   The DID or resource is temporarily suspended by policy or governance. This
   state is recoverable.

3. **revoked**
   The DID or resource authorization is revoked. A revoked resource SHOULD NOT
   be accepted for new trusted interactions unless a new DID or new
   authorization record is created.

4. **deactivated**
   The DID has been deactivated according to method rules. Deactivation does not
   require historical erasure.

Package-version lifecycle is distinct from DID lifecycle. A specific package
version MAY be superseded, suspended, expired, or revoked while the resource DID
remains active. Conversely, DID deactivation makes the resource subject inactive
even if older package artifacts are still reachable from caches or archives.
Discovery results SHOULD distinguish resource lifecycle state from package
version lifecycle state when both are present.

VC lifecycle is a third, independent state dimension. A VC MAY be revoked or
superseded while its subject DID remains active, and an active DID does not make
every VC issued for that DID current. A relying party MUST therefore distinguish
DID resolution state, package-version state, and VC credential state. The current
VC state is obtained from the issuer's `credentialStatus` service when one is
declared. Any independent application or deployment observation is outside this
method and MUST remain distinct from the issuer's VC status.

In addition, the method distinguishes among:

- active authentication authority;
- assertion authority;
- delegated authority;
- recovery authority;
- and resource operation authority.

The subject behind a resource may hold private keys and VC evidence used for
registration, update, download-time verification, or call-time mutual
verification. The execution party may be an Agent, an MCP Server, an API
service, or other server-side logic.

## 13. Method Operations

`did:oan` defines the method-specific requirements for creating, resolving,
updating, recovering, suspending, revoking authorization, and deactivating a
DID. The concrete transport, persistence, and authorization workflow are
implementation-specific.

The standard DID Method operations are:

- Create
- Read
- Update
- Deactivate

The method defines the semantics of the following additional state transitions;
it does not require a particular API or transaction format for invoking them:

- Recovery
- Delegate Capability
- Revoke Delegation
- Suspend
- Revoke Authorization

### 13.1 Create

Creation establishes a new DID record in the method's authoritative storage.

At creation time:

- the DID MUST be unique;
- the method-specific identifier MUST conform to Section 8;
- the DID Document MUST contain the DID subject in `id`;
- `oanMetadata.subjectType` and `oanMetadata.resourceType` MUST be set when the
  DID Document claims one of the method-defined OAN resource categories;
- semantic discovery information SHOULD be present for discoverable resources;
- and required signatures or controller authorizations MUST validate.

The initial document MAY use any one of the three configurations defined in
Sections 10 and 11. Supporting a configuration does not require a document to
publish verification methods for the other configurations.

If recovery authority is defined at creation time, it SHOULD be distinguishable
from normal authentication authority.

Creation authorization MUST be defined by the applicable authorization system.
A creation request MUST be rejected if it cannot prove control over the initial
controller material or satisfy the authority required by that system.
When a resource is issued by a Registrar, its `routing-code` MUST equal the
first five Base58 characters of that Registrar DID's `suffix-code`. When an
infrastructure DID is issued under an authorizing Root, the corresponding
Root-derived routing rule applies. These issuance checks are outside DID
resolution and MUST NOT be inferred from the identifier alone.

### 13.2 Read (Resolve)

For the `did:oan` method, the DID Method Read operation is realized through DID
resolution.

Resolution returns a DID Document and DID document metadata.

Resolvers for `did:oan` SHOULD return the information needed to:

- determine the active controller keys;
- inspect recovery and delegation semantics;
- discover service, manifest, download, or invocation endpoints;
- identify associated addresses;
- inspect semantic resource-description metadata;
- inspect protocol bindings and credential requirements;
- and inspect model-fingerprint bindings relevant to the subject.

### 13.3 Update

Update modifies a DID record while preserving DID identity.

For `did:oan`, updates MAY include changes to:

- verification methods;
- controller references;
- service endpoints;
- resource description;
- protocol bindings;
- package information;
- recovery references;
- address bindings;
- delegation records;
- credential requirements;
- lifecycle hints;
- and model-fingerprint metadata.

Implementations SHOULD distinguish between normal updates,
recovery-driven updates, delegation-related updates, and governance-driven
lifecycle changes.

An update MUST be authorized by the current controller, a valid capability
invocation authority, a valid recovery authority, or another governance
authority recognized by the deployment. Updates that change controller material,
service endpoints, package hashes, authorization references, or recovery
authority SHOULD be protected by stronger authorization policy than updates to
non-security-critical descriptive metadata.

Adding an ML-DSA-44 or other supported verification method to an existing DID
MUST be performed as an authorized update of the same DID and registration
record. It MUST NOT require resource re-registration, DID reassignment,
discovery-index deletion, or automatic replacement of otherwise valid VCs.
The update MUST preserve continuity by validating the pre-update controller or
recovery authorization under the previously valid document.

An update that changes algorithms MUST satisfy two independent checks:

1. the update authorization validates under the control relationships and
   cryptographic rules of the previous DID Document; and
2. the new DID Document proof validates under its declared configuration.

A new public key does not authorize its own addition. The update authorization
SHOULD bind the DID, the previous `versionId` or an immutable digest of the
previous document, the digest of the proposed document, and the update purpose.
Authoritative storage SHOULD apply an atomic version check and MUST reject an
update that does not extend the current version.

Adding and retiring verification methods are separate operations. A method
needed to verify an unexpired VC, a retained historical proof, or an active
authorization SHOULD remain in the DID Document. It MAY be removed by a later
authorized rotation if the required historical DID Document versions remain
resolvable. Before the only method capable of authorizing control updates is
removed, the current document MUST establish another valid control method or a
recovery path that can authorize subsequent updates. An update MUST NOT leave
the DID without usable control or recovery authority.

Adding a verification method does not by itself invalidate or require the
replacement of an existing VC. Continued use of a VC depends on its signature,
validity period, status, subject and issuer bindings, and the availability of
the verification method and document version on which it relies. An
application MAY reject an operation that requires ML-DSA-44 when the subject
does not provide it. The result MUST NOT be interpreted as DID deactivation,
credential revocation, or loss of OAN registration.

### 13.4 Recovery

Recovery replaces or restores control according to method recovery policy.

Recovery applies when:

- controller keys are lost;
- controller keys are compromised;
- operational ownership changes;
- or governance policy requires controlled key replacement.

Recovery MUST be authorized by a valid recovery authority as defined by the DID
Document or method rules.

For a recovery that changes algorithms, the recovery authorization MUST
validate under the last applicable recovery state, and the recovered document
proof MUST validate under the new document. A newly introduced verification
method is not evidence of authorization by the prior recovery authority.

### 13.5 Delegate Capability

`Delegate Capability` is a method-specific operation of `did:oan`.

It is used when a controller authorizes another DID, DID URL, or service-bound
identity to act within a defined scope.

A delegation operation SHOULD define:

- the delegator;
- the delegate;
- the delegated capability;
- the scope;
- the validity period;
- and any attached delegation proof.

### 13.6 Revoke Delegation

`Revoke Delegation` withdraws previously granted delegated authority.

Implementations SHOULD preserve a verifiable record that the delegation existed
and was later revoked, where legally and operationally appropriate.

### 13.7 Suspend

`Suspend` marks the DID subject or resource as temporarily not eligible for
trusted use.

For OAN infrastructure or governed resource subjects, authoritative suspension
SHOULD be reflected by the applicable external authorization system. DID
Document `lifecycleState` is only a local hint unless supported by authoritative
evidence.

### 13.8 Revoke Authorization

`Revoke Authorization` withdraws authorization for a governed resource or
infrastructure subject.

The DID Document MAY remain resolvable for historical verification, but relying
parties SHOULD reject new trusted use if current OAN authorization state is
revoked.

### 13.9 Deactivate

Deactivation marks the DID as no longer active.

For `did:oan`, deactivation:

- MUST NOT require historical erasure;
- SHOULD preserve verifiability of past controller and delegation facts where
  legally and technically possible;
- and SHOULD be reflected in DID document metadata using `deactivated: true`.

Deactivation MUST be authorized by the current controller, a valid recovery
authority, or a governance authority recognized by the deployment. Once
deactivated, a DID MUST NOT be reactivated as the same active subject unless the
deployment explicitly defines a recovery process that preserves the historical
deactivation evidence and prevents relying-party confusion.

## 14. DID Resolution

### 14.1 Resolution Output

Resolvers for `did:oan` MUST return outputs consistent with DID Core.

A successful DID resolution result MUST include:

- DID resolution metadata;
- a DID Document, unless the DID is not found, not resolvable, or a requested
  representation cannot be produced;
- and DID document metadata.

When a DID is deactivated, the resolver SHOULD return DID document metadata with
`deactivated: true`. The resolver MAY return the last known DID Document or an
empty DID Document according to deployment policy, but relying parties MUST
treat the DID as inactive for new trusted use.

### 14.2 DID Document Metadata

For `did:oan`, DID document metadata MAY include:

| Property | Type | Description |
| --- | --- | --- |
| `created` | string | DID creation time. |
| `updated` | string | Last update time. |
| `deactivated` | boolean | Whether the DID is deactivated. |
| `versionId` | string | Method-defined identifier for the returned DID Document version, when versioning is exposed. |
| `nextUpdate` | string | Time after which the returned document is expected to be updated, when applicable. |
| `nextVersionId` | string | Identifier of the next document version, when known. |
| `equivalentId` | array | Equivalent identifiers, only when the method can establish equivalence. |
| `canonicalId` | string | Canonical identifier, only when the method defines one. |
| `controllerState` | string | Current control state. |
| `networkScope` | string | Current network or domain scope. |
| `resolvedAddresses` | array | Resolved address bindings, if exposed by the resolver. |
| `authorizationState` | string | Current OAN authorization state if known to the resolver. |
| `packageState` | string | Current package or publication state if known. |
| `proofConfiguration` | string | Actual cryptographic configuration of the returned document proof, when exposed, such as `Ed25519`, `SM2/SM3`, or `ML-DSA-44`. |
| `proofVerificationMethod` | string | Verification-method DID URL referenced by the returned document proof, when exposed. |

The standard DID document metadata properties MUST use the meanings and time
formats defined by DID Core. Method-specific metadata such as
`authorizationState` and `packageState` is informational and MUST NOT replace
the standard `deactivated`, `versionId`, or resolution error semantics.

### 14.3 Resolution Semantics

If the DID identifies a subject with service, resource-description, address,
delegation, package, or model-fingerprint semantics, the resolver SHOULD return
the information required to:

1. determine current controller and authentication methods;
2. inspect recovery authority;
3. inspect available delegation-chain information;
4. discover service, manifest, download, and invocation endpoints;
5. inspect associated address bindings;
6. inspect semantic description and capability tags;
7. inspect protocol bindings and credential requirements;
8. inspect package and external authorization-proof references;
9. and inspect any model-fingerprint bindings relevant to the subject.

Resolution responses SHOULD identify or reference the registry data,
authorization evidence, package hash, signature, or other inputs used to
determine the DID Document and its metadata. Relying parties SHOULD NOT treat a
syntactically valid but unauthenticated response as authoritative.

A resolver MUST preserve the verification methods, proof fields, context
entries, and encodings in the authoritative DID Document. It MUST NOT translate
between cryptographic configurations. If local policy disables a configuration,
the resolver MUST NOT report the DID as `notFound`; it SHOULD report a
processing or verification error that distinguishes an existing DID from an
unsupported local capability.

A resolver that supports `versionId` or `versionTime` MUST return the requested
version or an error, not the current version. If historical resolution is not
reliable, a verification method required by an unexpired credential or retained
proof SHOULD remain in the current DID Document.

If resolution fails, the resolver MUST return DID Resolution Metadata containing
an `error` value and MUST NOT return a document that could be mistaken for a
successful result. The method uses the DID Core error values:

- `invalidDid` when the input does not conform to Section 8;
- `notFound` when no DID Document can be found for a syntactically valid DID;
- `representationNotSupported` when the requested representation is not
  supported.

Other implementation failures SHOULD use the applicable DID Resolution error
defined by the DID Resolution specification and MUST NOT be reported as
`notFound`. A successful resolution SHOULD include `contentType` in resolution
metadata when a representation is returned.

### 14.4 Verification Diagnostics and Caching

A resolver or verifier SHOULD distinguish at least the following conditions in
its internal diagnostics:

- `unsupportedCryptographicConfiguration`, when a declared configuration is
  known but unavailable or disabled;
- `invalidKeyEncoding`, when public verification material has an invalid
  encoding, prefix, length, or algorithm identifier;
- `proofKeyMismatch`, when the proof configuration does not match the referenced
  verification method;
- `invalidProof`, when cryptographic verification fails;
- `invalidVerificationRelationship`, when the referenced method is not
  authorized for the asserted proof purpose; and
- `invalidVersionContinuity`, when an update does not validly extend the
  preceding document state.

An unauthenticated external interface MAY map these conditions to fewer public
error categories to avoid exposing a key or capability enumeration oracle. It
MUST preserve sufficient internal detail for interoperable diagnosis and MUST
NOT map an existing but unsupported configuration to `notFound`.

A cached proof-verification result MUST be bound to at least the immutable DID
Document version or digest, the proof configuration, and the verification
method DID URL. A change to the document version, algorithm, public key, proof
configuration, or verification relationship MUST invalidate the earlier
verification result. Cache freshness alone MUST NOT substitute for current
credential status, authorization state, or lifecycle checks.

## 15. Discovery and Distribution Semantics

Applications that implement semantic discovery MAY index DID Documents using:

- `oanMetadata.subjectType`;
- `oanMetadata.resourceType`;
- `oanMetadata.resourceDescription`;
- `oanMetadata.capabilityTags`;
- `oanMetadata.protocolBindings`;
- `service`;
- `oanMetadata.packageInfo`;
- and deployment-approved `attributes`.

Applications MAY index package versions and historical metadata according to
their own policy. This method does not define query syntax, result ordering,
version selection, Root-to-Discovery distribution, CDN behavior, or artifact
hosting. Relying parties remain responsible for verifying signatures, content
hashes, controller authorization, and any external authorization evidence
before trusted use.

Registrar services MUST NOT reject an otherwise valid update, query, or status
operation solely because a DID Document does not declare an ML-DSA-44 method.
Discovery and CDN services MUST NOT filter an otherwise eligible resource solely
because its DID Document uses Ed25519 or SM2/SM3. Resolvers MUST continue to
resolve conforming documents created under earlier versions of this
specification. These requirements preserve ecosystem compatibility; they do not
change the separation between DID resolution, registration, discovery, content
distribution, and application policy.

## 16. DID Document Examples

The examples in this section focus on subject, service, and OAN metadata
structure. A published DID Document MUST additionally include the top-level
`proof` and follow the proof processing defined in Sections 10 and 11;
the examples are intentionally abbreviated, non-normative structural fragments,
and MUST NOT be interpreted as standalone conforming DID Documents. In
particular, an implementation MUST add every required relationship,
verification method, controller value, and proof before publishing an example
shape as a DID Document.

### 16.1 Agent Service Example

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz",
  "controller": "did:oan:2Xr85:4FvNq8Zp2XcR6tYa3Mb7Ws9DhK5GjLeU",
  "verificationMethod": [
    {
      "id": "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz",
      "publicKeyMultibase": "z6Mkexample"
    }
  ],
  "authentication": [
    "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz#key-1"
  ],
  "assertionMethod": [
    "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz#key-1"
  ],
  "service": [
    {
      "id": "did:oan:2Xr85:7YpQm9Kx2VnRb6Ts3WfHa4Cd5Ej8LgNz#agent-endpoint",
      "type": "OANAgentService",
      "serviceEndpoint": "https://agent.example.org/api",
      "protocol": "a2a",
      "version": "1.0.0"
    }
  ],
  "oanMetadata": {
    "subjectType": "agent_service",
    "resourceType": "agent_service",
    "publisherDid": "did:oan:2Xr85:4FvNq8Zp2XcR6tYa3Mb7Ws9DhK5GjLeU",
    "authorizedDomains": [
      "finance"
    ],
    "resourceDescription": {
      "name": "Financial Analysis Agent",
      "description": "A professional Agent Service for financial report analysis and risk summarization.",
      "capabilityTags": [
        "finance.report.analysis",
        "finance.risk.summary"
      ],
      "useCaseExamples": [
        "Analyze listed company annual reports.",
        "Summarize market risk signals for a due-diligence workflow."
      ]
    },
    "protocolBindings": [
      {
        "id": "binding-a2a",
        "protocol": "a2a",
        "version": "1.0.0",
        "transport": "http",
        "serviceRef": "#agent-endpoint",
        "auth": ["signed-oan-envelope", "vc-presentation"]
      }
    ],
    "modelFingerprints": [
      {
        "id": "#model-1",
        "modelProvider": "ExampleAI",
        "modelName": "example-model",
        "modelVersion": "2026-04",
        "fingerprint": "sha256:abcdef0123456789",
        "fingerprintAlgorithm": "sha-256",
        "bindingPurpose": "agent-identity",
        "created": "2026-04-29T10:00:00Z"
      }
    ],
    "lifecycleState": "active"
  }
}
```

### 16.2 Skill Example

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:oan:2Xr85:5HkPq7Vm3RdT9Ya2WcX8Ns4Bf6GjLeZu",
  "controller": "did:oan:2Xr85:8LcR3Vn5YpQw2Tx7Mb9Zd4Fa6GhKsEuJ",
  "verificationMethod": [
    {
      "id": "did:oan:2Xr85:5HkPq7Vm3RdT9Ya2WcX8Ns4Bf6GjLeZu#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:oan:2Xr85:5HkPq7Vm3RdT9Ya2WcX8Ns4Bf6GjLeZu",
      "publicKeyMultibase": "z6Mkskillexample"
    }
  ],
  "authentication": [
    "did:oan:2Xr85:5HkPq7Vm3RdT9Ya2WcX8Ns4Bf6GjLeZu#key-1"
  ],
  "service": [
    {
      "id": "did:oan:2Xr85:5HkPq7Vm3RdT9Ya2WcX8Ns4Bf6GjLeZu#manifest",
      "type": "OANSkillManifest",
      "serviceEndpoint": "https://github.com/example-org/contract-review-skill/releases/download/v1.0.0/skill.json",
      "protocol": "https",
      "version": "1.0.0"
    }
  ],
  "oanMetadata": {
    "subjectType": "skill",
    "resourceType": "skill",
    "publisherDid": "did:oan:2Xr85:8LcR3Vn5YpQw2Tx7Mb9Zd4Fa6GhKsEuJ",
    "authorizedDomains": [
      "legal"
    ],
    "resourceDescription": {
      "name": "Contract Review Skill",
      "description": "A reusable Skill for reviewing contracts, extracting clauses, and identifying legal risk signals.",
      "capabilityTags": [
        "legal.contract.review",
        "legal.risk.identification"
      ],
      "inputSchema": "https://example.org/schemas/contract-review-input.json",
      "outputSchema": "https://example.org/schemas/contract-review-output.json",
      "useCaseExamples": [
        "Review a sales contract and highlight termination clauses.",
        "Identify high-risk liability clauses in a draft agreement."
      ]
    },
    "implementationLinks": [
      {
        "relation": "implemented_by",
        "targetDid": "did:oan:2Xr85:9MaT4Xq6VnRb2Yp7Wc3Zd8Ef5GjKsHuL",
        "targetService": "did:oan:2Xr85:9MaT4Xq6VnRb2Yp7Wc3Zd8Ef5GjKsHuL#agent-endpoint"
      }
    ],
    "packageInfo": {
      "manifestUrl": "https://github.com/example-org/contract-review-skill/releases/download/v1.0.0/skill.json",
      "downloadUrl": "https://github.com/example-org/contract-review-skill/releases/download/v1.0.0/contract-review-skill.zip",
      "packageHash": "sha256:1234567890abcdef",
      "metadataHash": "sha256:abcdef1234567890",
      "rootProofRef": "https://root.example.org/proofs/skill-contract-review-1.0.0.json",
      "version": "1.0.0",
      "versionScheme": "semver",
      "createdAt": "2026-06-01T00:00:00Z"
    }
  }
}
```

### 16.3 MCP Server Example

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:oan:2Xr85:3NqV7Yp5TxRb9Wc2Md6Za4Ef8GhKsJuL",
  "controller": "did:oan:2Xr85:8LcR3Vn5YpQw2Tx7Mb9Zd4Fa6GhKsEuJ",
  "service": [
    {
      "id": "did:oan:2Xr85:3NqV7Yp5TxRb9Wc2Md6Za4Ef8GhKsJuL#mcp",
      "type": "OANMCPServer",
      "serviceEndpoint": "https://mcp.example.org/legal",
      "protocol": "mcp",
      "version": "2025-06"
    }
  ],
  "oanMetadata": {
    "subjectType": "mcp_server",
    "resourceType": "mcp_server",
    "resourceDescription": {
      "name": "Legal Tools MCP Server",
      "description": "An MCP Server exposing legal search and clause-analysis tools.",
      "capabilityTags": [
        "legal.search",
        "legal.clause.analysis"
      ],
      "useCaseExamples": [
        "Search legal precedents.",
        "Analyze a contract clause through MCP tools."
      ]
    },
    "protocolBindings": [
      {
        "protocol": "mcp",
        "version": "2025-06",
        "transport": "http",
        "serviceRef": "#mcp",
        "summary": {
          "tools": ["case_search", "clause_analyzer"]
        },
        "auth": ["vc-presentation"]
      }
    ]
  }
}
```

### 16.4 Tool / API Example

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:oan:2Xr85:7BcD3Fg5HjK8Mn9Pq2Rs4Tv6WxYzA1Ee",
  "controller": "did:oan:2Xr85:2QwR6Ty8VpXc3Mb7Nz4Fd9Gh5KsJeLuA",
  "service": [
    {
      "id": "did:oan:2Xr85:7BcD3Fg5HjK8Mn9Pq2Rs4Tv6WxYzA1Ee#api",
      "type": "OANToolAPI",
      "serviceEndpoint": "https://api.example.org/risk-score",
      "protocol": "https",
      "version": "1.0.0"
    }
  ],
  "oanMetadata": {
    "subjectType": "tool_api",
    "resourceType": "tool_api",
    "resourceDescription": {
      "name": "Enterprise Risk Score API",
      "description": "A callable API that calculates enterprise risk scores from structured company data.",
      "capabilityTags": [
        "finance.risk.score",
        "enterprise.analysis"
      ],
      "inputSchema": "https://example.org/schemas/risk-input.json",
      "outputSchema": "https://example.org/schemas/risk-output.json",
      "useCaseExamples": [
        "Score a supplier before procurement onboarding.",
        "Evaluate enterprise risk as part of a due-diligence workflow."
      ]
    },
    "credentialRequirements": [
      {
        "purpose": "invoke",
        "credentialType": "OANServiceAccessCredential",
        "issuer": "did:oan:2Xr85:6JrTn2Qw8VcY5LpM9XzA3Bd4Ef7GhKsU",
        "required": true
      }
    ]
  }
}
```

### 16.5 SM2/SM3 Verification Example

The following non-normative fragment shows the OAN-defined SM2/SM3
configuration. The abbreviated values are placeholders rather than executable
test vectors.

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1"
  ],
  "id": "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456",
  "controller": "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456",
  "verificationMethod": [{
    "id": "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456#key-sm2",
    "type": "SM2VerificationKey2020",
    "controller": "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456",
    "publicKeyJwk": {
      "kty": "EC",
      "crv": "SM2",
      "x": "base64url-encoded-32-byte-x-coordinate",
      "y": "base64url-encoded-32-byte-y-coordinate"
    }
  }],
  "authentication": [
    "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456#key-sm2"
  ],
  "assertionMethod": [
    "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456#key-sm2"
  ],
  "proof": {
    "type": "SM2Signature2020",
    "created": "2026-12-04T00:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:oan:2Xr85:Yabcdefghijkmnopqrstuvwxyz123456#key-sm2",
    "proofValue": "zSM2SignaturePlaceholder"
  }
}
```

### 16.6 ML-DSA-44 Verification Example

The following non-normative fragment shows the standard
`mldsa44-jcs-2024` configuration. The abbreviated multibase values are
placeholders rather than executable test vectors.

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/data-integrity/v2",
    "https://w3id.org/security/multikey/v1"
  ],
  "id": "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456",
  "controller": "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456",
  "verificationMethod": [{
    "id": "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456#key-mldsa44",
    "type": "Multikey",
    "controller": "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456",
    "publicKeyMultibase": "u...1753-characters-including-prefix..."
  }],
  "authentication": [
    "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456#key-mldsa44"
  ],
  "assertionMethod": [
    "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456#key-mldsa44"
  ],
  "proof": {
    "type": "DataIntegrityProof",
    "cryptosuite": "mldsa44-jcs-2024",
    "created": "2026-12-04T00:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:oan:2Xr85:Zabcdefghijkmnopqrstuvwxyz123456#key-mldsa44",
    "proofValue": "u...3228-characters-including-prefix..."
  }
}
```

### 16.7 Multiple Verification Methods with One Document Proof

The following non-normative fragment illustrates three independent verification
methods in one DID Document. The document has one top-level proof, made with the
Ed25519 method. Publishing several methods does not create a hybrid signature
and does not authorize a method for a relationship in which it is not listed.
The abbreviated key and signature values are placeholders.

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://openagenet.xyz/did-oan-specs/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1",
    "https://w3id.org/security/data-integrity/v2",
    "https://w3id.org/security/multikey/v1"
  ],
  "id": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
  "controller": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
  "verificationMethod": [
    {
      "id": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-ed25519",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
      "publicKeyMultibase": "z6MkEd25519PublicKeyPlaceholder"
    },
    {
      "id": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-sm2",
      "type": "SM2VerificationKey2020",
      "controller": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
      "publicKeyJwk": {
        "kty": "EC",
        "crv": "SM2",
        "x": "base64url-encoded-32-byte-x-coordinate",
        "y": "base64url-encoded-32-byte-y-coordinate"
      }
    },
    {
      "id": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-mldsa44",
      "type": "Multikey",
      "controller": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
      "publicKeyMultibase": "u...1753-characters-including-prefix..."
    }
  ],
  "authentication": [
    "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-ed25519",
    "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-mldsa44"
  ],
  "assertionMethod": [
    "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-ed25519",
    "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-sm2",
    "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-mldsa44"
  ],
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2026-12-04T00:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-ed25519",
    "proofValue": "zEd25519SignaturePlaceholder"
  }
}
```

### 16.8 Continuity-Preserving Algorithm Addition

An Ed25519-controlled DID can add an ML-DSA-44 method without changing its DID.
The update is accepted only after the update authorization has been verified
against the preceding Ed25519-controlled version and the new document proof has
been verified against the method selected by the new document. The transition
can be summarized as follows:

```json
{
  "did": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456",
  "previousVersionId": "7",
  "newVersionId": "8",
  "updateAuthorizationMethod": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-ed25519",
  "addedVerificationMethod": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-mldsa44",
  "newDocumentProofMethod": "did:oan:2Xr85:6AbcDefghijkmnopqrstuvwxyz123456#key-mldsa44"
}
```

The transition record is explanatory rather than a wire-format update request.
An implementation MUST bind its actual authorization to the previous version
and proposed document as specified in Section 13.3. The Ed25519 method remains
available while an unexpired credential, retained proof, or active authorization
still depends on it, unless reliable historical resolution is available.

### 16.9 Conformance Test Vectors

Before the SM2/SM3 and ML-DSA-44 additions can be designated as the current
interoperable specification, the OAN specification distribution MUST publish
machine-readable, executable vectors covering:

1. the established Ed25519 DID Document and proof regression case;
2. an SM2 JWK document, its canonical signing input, distinguished identifier,
   fixed-width signature, and valid proof;
3. an ML-DSA-44 Multikey document, decoded multicodec and public-key bytes, JCS
   inputs, both SHA-256 digests, their 64-byte concatenation, and valid proof;
4. a document containing all three methods and one valid top-level proof;
5. a continuity-preserving Ed25519-authorized update that adds ML-DSA-44; and
6. negative cases for a wrong multicodec, malformed SM2 coordinates, proof and
   key mismatch, missing context, invalid verification relationship, altered
   signed content, and invalid version continuity.

Each positive vector MUST contain the complete input, canonical intermediate
values required by its configuration, public verification material, proof, and
expected result. Each negative vector MUST identify the single mutation and the
expected error category. The same vectors MUST pass the OAN Rust, TypeScript,
and resolver implementations. The placeholder values in Sections 16.1 through
16.8 are illustrative and MUST NOT be used as conformance vectors.

## 17. DID Core Alignment

`did:oan` uses the DID Core data model and defines the following method-specific
semantics:

- DID Core `verificationMethod` is used instead of legacy key-description
  conventions;
- transport-specific HTTP request and response payloads are not standardized
  because DID Core does not require a DID method to define a single transport
  API;
- OAN-specific semantic fields are method extensions and do not replace DID Core
  controller, authentication, assertion, or service semantics;
- resource descriptions are used for discovery and interoperability, not as
  executable policy;
- Ed25519, OAN SM2/SM3, and ML-DSA-44 verification material is distinguished
  by explicit method and proof types rather than key length or local policy;
- a proof is bound to one configuration and no hybrid-signature semantics are
  implied by publishing multiple verification methods;
- DID updates can add cryptographic capabilities without re-registering the
  subject or invalidating otherwise valid historical material;
- and fields are classified as required, optional, metadata-level, or
  deployment-specific according to DID Core processing expectations.

## 18. Security Considerations

### 18.1 Controller Compromise

If a controller key is compromised, an attacker can attempt unauthorized
updates, service redirection, package replacement, or delegation abuse.
Implementations SHOULD support recovery and SHOULD separate authentication from
longer-term recovery authority where appropriate.

Implementations SHOULD support key rotation and SHOULD record enough update
history or evidence for relying parties to distinguish legitimate rotation from
unauthorized controller replacement.

### 18.2 Resource Misrepresentation

A DID subject can falsely describe its capabilities, endpoints, schemas, or
examples. Relying parties SHOULD verify package hashes, publisher signatures,
VC evidence, service authorization, and runtime behavior where appropriate.

### 18.3 Delegation Abuse

Delegation relationships SHOULD be scoped, time-bounded where appropriate, and
revocable. Implementations SHOULD ensure that delegated capabilities do not
exceed the intended scope.

### 18.4 Resolver Trust

Resolvers SHOULD NOT be treated as the sole source of truth. Relying parties
SHOULD verify controller keys, delegation evidence, authorization references,
package hashes, and other security-relevant metadata.

Resolver operators SHOULD protect against cache poisoning, stale-state replay,
incorrect deactivation status, downgrade of verification material, and
unauthorized substitution of service endpoints or package references.

### 18.5 Address and Service Misbinding

Because `did:oan` can expose service and address bindings, implementations
SHOULD protect against stale, malicious, or unauthorized endpoint reassignment.

Service endpoints can reveal network locations and can redirect relying parties
to attacker-controlled systems if improperly updated. Relying parties SHOULD
verify that service endpoints are bound to the DID subject through controller
authorization, VC evidence, package proof, or other authoritative evidence.

### 18.6 Model-Fingerprint Misrepresentation

Where model fingerprints are used, implementations SHOULD clarify the
provenance, scope, and meaning of the fingerprint and SHOULD NOT imply stronger
assurance than the fingerprinting method actually provides.

### 18.7 Download and Invocation Authorization

For downloadable Skills or callable services, the provider MAY require the
requester to present VC evidence or signed OAN envelopes before download,
invocation, or session setup. Requesters SHOULD also verify provider DID
Documents, package hash, endpoint binding, and current authorization state
before trusted use.

### 18.8 Identifier Confusion and Normalization

Because both `routing-code` and `suffix-code` are case-sensitive, implementations
MUST apply the canonical serialization rules in Section 8 consistently.
Inconsistent case handling can cause two different DIDs to be treated as the
same identifier, or one DID to be unresolvable in some resolvers.

Implementations MUST NOT infer subject category, authorization domain, role,
trust level, or security status from either identifier segment. Registrars and
Discovery nodes MUST validate `oanMetadata.subjectType` and
`oanMetadata.resourceType` as document data and MUST NOT reconstruct those
values from `routing-code`.

### 18.9 Version and Package Downgrade

Attackers can attempt to replay an old DID Document, serve a stale package as
the latest active release, replace a package while preserving a version string,
or exploit ambiguity in hash algorithms. Relying parties SHOULD verify the
latest active version status, package hash, metadata hash, hash algorithm, and
lifecycle state before download or invocation.

Applications that maintain package indexes SHOULD protect them against
stale-state replay and SHOULD make historical-version responses explicit.
Implementations SHOULD reject a package or manifest when its declared version,
package hash, or metadata hash does not match the DID Document or response used
to obtain it.

### 18.10 Extension Property Misuse

OAN method-specific properties are intended to support discovery, governance,
and interoperability. They MUST NOT be interpreted as executable policy unless
the relying party has explicitly adopted the relevant OAN profile. In
particular, descriptive capability metadata MUST NOT be treated as proof that a
resource is safe, authorized, or semantically correct.

### 18.11 Cryptographic Downgrade and Algorithm Confusion

Before cryptographic verification, implementations MUST bind the proof type,
`cryptosuite` value when required, verification-method type, public-key
encoding, proof encoding, and signature procedure. Cross-suite substitution
and algorithm fallback MUST be rejected.

Applications MAY define an algorithm policy for an operation. The policy SHOULD
be explicit and MUST NOT be inferred from the order of verification methods.
Adding an ML-DSA-44 method does not invalidate Ed25519 or SM2/SM3 methods.

### 18.12 ML-DSA-44 Scope and Resource Limits

ML-DSA-44 provides a post-quantum signature option for objects protected by its
proof. It does not protect transport security, symmetric encryption, Sui
accounts, resolver infrastructure, or stored secrets, and does not make the OAN
system as a whole quantum-resistant. Deployments requiring post-quantum
protection at those layers MUST assess them separately.

ML-DSA-44 public keys and signatures are larger than Ed25519 and SM2 values.
Parsers and resolvers MUST enforce the lengths in Sections 10 and 11 before
decoding or verifying untrusted values. They MUST also enforce document-size
and nesting limits and SHOULD enforce request-rate and CPU limits. A size error
MUST be reported as invalid input or a resource-limit error and MUST NOT trigger
algorithm fallback.

ML-DSA-44 implementations MUST conform to
[FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), use a
cryptographically secure random source as required by the implementation, and
follow the
[W3C Credentials Community Group Quantum-Safe Cryptosuites report](https://www.w3.org/community/reports/credentials/CG-FINAL-di-quantum-safe-20260422/)
for `mldsa44-jcs-2024`. JSON canonicalization MUST follow
[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785). The community report is not
a W3C Recommendation; implementers SHOULD track its maturity and test against
published interoperability vectors.

The Quantum-Safe Cryptosuites report defines `mldsa44-jcs-2024` as
experimental and does not recommend production use. A production deployment
MUST document its acceptance of this risk, pin the reviewed specification and
library versions, pass published and cross-implementation test vectors, and
define an upgrade procedure. Production signing MUST NOT use fixed test
randomness.

### 18.13 Context Integrity

Changing a remote JSON-LD context can change term interpretation without
changing a DID Document. Implementations SHOULD pin the approved bytes or
digest of each context and SHOULD avoid unrestricted network retrieval during
verification. Verification MUST fail if a required context cannot be obtained
with the expected integrity. A processor MUST use the applicable historical
context when verifying a historical DID Document.

## 19. Privacy Considerations

### 19.1 Data Minimization

Identity-related metadata SHOULD be minimized to what is needed for
interoperability and verification. Sensitive personal information SHOULD NOT be
embedded into a DID Document unless strictly necessary.

### 19.2 Public Metadata Awareness

Because DID Documents are often publicly resolvable, method-specific properties
such as `attributes`, `service`, `addressBindings`, `delegationChain`,
`resourceDescription`, `agentDescription`, `modelFingerprints`,
`credentialRequirements`, and `packageInfo` SHOULD be populated with care.

### 19.3 Encrypted or Protected Attributes

Where application-specific metadata is sensitive, implementations MAY use
protected references or encrypted payload strategies and indicate their use
through the `attributes.encrypt` field or service-mediated access control
patterns.

### 19.4 Correlation Risk

Stable DIDs, service endpoints, address bindings, capability tags, package
links, and model fingerprints can make resources, operators, or users easier to
correlate across contexts. Deployments SHOULD avoid placing unnecessary personal
data, account data, private endpoints, or operational topology in public DID
Documents.

### 19.5 Endpoint and Download Privacy

Discovery and download flows can reveal requester interests. Providers and
Discovery nodes SHOULD avoid unnecessary logging, SHOULD use transport security,
and MAY require privacy-preserving authorization flows where sensitive Skills,
Tools, APIs, or Agent Services are involved.

## 20. IANA and Registry Considerations

If `did:oan` is submitted to the W3C DID Method Registry, its registration
SHOULD identify its resource-identity scope, semantic and service bindings,
control and recovery model, and the independently selectable Ed25519, OAN
SM2/SM3, and ML-DSA-44 configurations.

## 21. Conclusion

`did:oan` is a DID method for OAN Agent ecosystem resources. It supports:

- Agent Service, Skill, MCP Server, Tool / API, and infrastructure-node
  identity;
- semantic description and capability tags for Discovery;
- service, manifest, download, and invocation endpoint discovery;
- controller, delegation, recovery, and VC-backed trust semantics;
- package-integrity and lifecycle references;
- optional model-fingerprint bindings;
- and independently selectable Ed25519, OAN SM2/SM3, and ML-DSA-44 proofs,
  without requiring existing subjects to re-register or change their DIDs.

These properties support identification, control, discovery, distribution, and
verification of Agent ecosystem resources across heterogeneous protocols and
service environments.
