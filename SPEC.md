# KORS Specification

| | |
|---|---|
| **Version** | 0.2 (public draft) |
| **Date** | 30 November 2026 |
| **Author** | Sean Lamet, for Dekrow |
| **License** | [CC BY 4.0](LICENSE) |
| **Canonical source** | https://github.com/dekrow-corp/kors |
| **Language** | English is the normative text. Translations are listed in [translations/](translations/). |

## Status of this document

This is version 0.2 of the KORS specification. It replaces version 0.1 of 18 November 2026. It is a draft: the five criteria are stable, their detailed requirements may still change before version 1.0. Every change is recorded in the [CHANGELOG](CHANGELOG.md). Feedback is welcome through the issue tracker of the canonical repository; see [CONTRIBUTING.md](CONTRIBUTING.md).

## 1. Purpose and scope

KORS (Kernel for Operations and Resources System) names an architecture property of a set of production management applications: MES, QMS, CMMS, DMS, PLM and any other application at Level 3 of ISA-95. It is not a product, not a technology and not a trademark.

A system may call itself KORS if it satisfies the five criteria of section 4. All five, not four out of five.

KORS constrains how applications are built so that they never need to be integrated with one another. It does not describe how to connect existing software after the fact, how to collect machine data, or how to organize a plant-wide data space. Those problems have their own answers, several of which are listed in section 12.

Sections 2 to 8 are normative. Sections 9 to 14 are informative.

## 2. Conformance language

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL in this document are to be interpreted as described in BCP 14 ([RFC 2119], [RFC 8174]) when, and only when, they appear in all capitals.

Each requirement has a stable identifier (C1.1, C3.4, B2.3...). Identifiers are never reused: a removed requirement leaves a gap.

## 3. Terminology

- **System**: the set of services, operated together for one organization, for which a KORS conformance claim is made.
- **Service**: an independently deployable unit that carries one business capability (work order tracking, non-conformance management, maintenance...).
- **Owner**: the only service allowed to modify a given piece of data. Other services read it or receive it.
- **Event**: a past, immutable business fact published by the owning service ("work order started", "part scrapped", "machine down").
- **Contract**: the published, versioned description of an exchange: schema, semantics and compatibility rules.
- **Common vocabulary**: the set of types and identifiers used in contracts for entities shared between services.
- **Extension**: a named addition to the common vocabulary, typically for an industry sector, that does not modify the core.
- **Boundary**: the point where a system that is not KORS exchanges with a KORS.
- **Adapter**: a service that sits on a boundary and translates between an external system and the common vocabulary.
- **Binding**: a named way to satisfy one or more requirements with an existing standard (section 8). No binding is required.
- **Manifest**: the machine-readable part of a conformance claim (clause 7.6).
- **Customer**: the organization whose production the system manages and whose data it holds.
- **Vendor**: the organization that supplies one or more services. A system may have several vendors, and the customer may be its own vendor.

## 4. The five criteria

### C1. Event-based communication

- **C1.1** Every change of business state that is useful outside a service MUST be published as an event by its owner.
- **C1.2** Every event type MUST be described by a published, versioned contract.
- **C1.3** Synchronous reads between services are permitted. A service MUST NOT depend on the availability of another service to perform its main function.
- **C1.4** Batch file synchronization between services MUST NOT be used.
- **C1.5** The transport is not prescribed (MQTT, NATS, Kafka, AMQP or any other).
- **C1.6** Every event MUST carry at least: a unique identifier, its type, the version of its contract, the time the fact occurred, and the identity of the publishing service.
- **C1.7** Consumers SHOULD tolerate duplicated and out-of-order events. The delivery guarantees a service offers SHOULD be stated in its contracts.
- **C1.8** Each service MUST document its main function and every synchronous dependency it has on another service.

Note: C1.4 applies between services. An adapter (section 5) may read or write files when that is the only interface an external system offers; what it exchanges with the other services is events.

Note: C1.8 is what makes C1.3 testable. The main function a service declares is the one that must survive when another service is stopped, and the declared dependencies say which services to stop.

### C2. Common vocabulary at the boundaries

- **C2.1** Contracts MUST express shared entities (equipment, material and lot, personnel, work order, process segment, non-conformance...) in a common vocabulary.
- **C2.2** This vocabulary SHOULD derive from ISA-95 / IEC 62264 (Parts 2 and 4). Every deviation MUST be documented.
- **C2.3** Each service remains free in its internal model and its persistence. There MUST NOT be a database shared between services.
- **C2.4** Identifiers of shared entities MUST be stable and unambiguous from one service to another.
- **C2.5** Sector extensions (EN 9100, IATF 16949...) MAY enrich the vocabulary as named extensions, without modifying the core.
- **C2.6** The common vocabulary MUST be published in a machine-readable, versioned form, under a namespace identified by a URI. Every deviation from the model it derives from MUST be recorded in that published form.

Note: C2.6 does not prescribe the format (section 6). The namespace URI identifies the vocabulary; it does not have to resolve to a document.

### C3. Autonomy of each service

- **C3.1** Each service MUST be deployable, upgradable and restartable without redeploying the others.
- **C3.2** The failure of one service MUST NOT stop the others. Degraded behavior SHOULD be documented.
- **C3.3** Each service MUST own its data.
- **C3.4** An incompatible change to a contract MUST result in a new version. The previous version MUST remain served for a documented period.
- **C3.5** Consumers SHOULD ignore fields they do not know, so that a compatible addition to a contract does not break them.

### C4. Modular adoption

- **C4.1** Each service MUST deliver value that is usable on its own.
- **C4.2** Adding a service MUST NOT require modifying the existing services: the new service subscribes to the events it needs.
- **C4.3** Removing a service MUST NOT break the others beyond the functions that depend on it explicitly and in a documented way.

### C5. Open data

- **C5.1** The vocabulary and the contracts MUST be documented and accessible to the customer without condition.
- **C5.2** The customer MUST be able to export all of its data in a documented format, without intervention from the vendor.
- **C5.3** A documented access API MUST exist. As a minimum, it MUST allow a client to discover the types of the common vocabulary and to read the shared entities. It SHOULD follow an open standard where one covers the need; the i3X binding (section 8) is one way to do so.
- **C5.4** The system MUST be hostable on an infrastructure chosen by the customer.
- **C5.5** The end of the contractual relationship, whatever its cause, MUST NOT deprive the customer of its data. The export of C5.2 MUST remain available after the contract has ended: for a documented period when the vendor hosts the system, and without time limit when the customer hosts it.

Note: C5.3 does not say which service serves the API. In a system with no shared database (C2.3), each owner may serve its own data, or a dedicated service may serve the data of several owners. In both cases the service that serves the API is a service like any other and satisfies C1 to C5.

Note: the API of C5.3 may serve less than the system has ever held, for example only the entities of a retention period. Such a limit is part of the documentation of the API. The export of C5.2 has no such limit: it covers all the data.

## 5. The boundary

A KORS rarely lives alone: the plant has an ERP, machines, sometimes a historian or an existing PLM. These systems are not KORS and do not have to be.

- An external system is integrated through a dedicated **adapter**, which translates its data to the common vocabulary and back (an anti-corruption layer).
- The adapter is a service like any other: it MUST satisfy C1 to C5.
- An existing UNS MAY serve as a transport or as a source. A KORS MAY publish to a UNS.
- The exact promise: **nothing to integrate between KORS services, one single boundary to maintain per external system.**

## 6. What KORS does not require

- A particular technology, broker, language, cloud, identity provider or orchestrator.
- A single vendor: two services from two different vendors can form a KORS.
- That the code of the services be open source. Only the data, the vocabulary and the contracts must be open.
- The presence of a UNS.
- A particular contract description format. CloudEvents, AsyncAPI, Protocol Buffers, JSON Schema or any other documented format is acceptable.
- A particular format for the common vocabulary. JSON Schema, Protocol Buffers or any other documented, machine-readable format is acceptable.
- Any binding (section 8). A system conforms with or without one.

## 7. Conformance

- **7.1** A system conforms to a given version of this specification if it satisfies every MUST and MUST NOT requirement of sections 4 and 5. There is no partial conformance: a system that satisfies four criteria out of five is not KORS.
- **7.2** A requirement expressed with SHOULD may be left unsatisfied only if the deviation and its reason are documented.
- **7.3** A conformance claim MUST state the version of the specification, the scope of the claim (which services, which deployment) and where the evidence of section 9 can be consulted.
- **7.4** Conformance is self-declared. This specification defines no certification body and no mark. A claim MUST NOT state or imply that it has been verified or endorsed by the authors of this specification.
- **7.5** Conformance is a property of a deployed system, not of a single product. A product on its own can be described as "designed for KORS" if it satisfies every requirement that applies to an individual service.
- **7.6** A conformance claim MUST be accompanied by a machine-readable manifest. The manifest MUST conform to the JSON Schema [JSONSCHEMA] published in the canonical repository for the version claimed: [schemas/kors-conformance.schema.json](schemas/kors-conformance.schema.json).
- **7.7** The manifest MUST list every binding claimed (section 8). A binding that is not listed is not claimed.

The manifest does not change clause 7.4. Conformance remains self-declared: a manifest that validates against the schema is well formed, not verified.

A template for conformance statements is provided in [CONFORMANCE.md](CONFORMANCE.md).

## 8. Bindings

Several requirements of section 4 can be satisfied with a standard that already exists. A binding says how, precisely enough for a third party to check it.

### B1. Bindings in general

- **B1.1** A binding is a named way to satisfy one or more requirements of section 4 with an existing standard. It states the requirements it covers and the version of the standard it targets. Its rules are versioned with this specification.
- **B1.2** No binding is required. A system conforms to this specification with or without bindings, and MAY satisfy the same requirements by other means.
- **B1.3** A system that claims a binding MUST satisfy every MUST and MUST NOT rule of that binding. Clause 7.2 applies to its SHOULD rules.
- **B1.4** A binding adds rules. It never removes or relaxes a requirement of sections 4 and 5.
- **B1.5** Only the bindings defined in this section can be claimed. Using a standard without claiming its binding is always permitted and needs no declaration.

This version defines two bindings:

| Binding | Name | Covers | Standard targeted |
|---|---|---|---|
| CloudEvents binding | `cloudevents` | C1.6 | CloudEvents 1.0 [CLOUDEVENTS] |
| i3X binding | `i3x` | C5.3 | i3X 1.0 [I3X] |

### B2. CloudEvents binding

CloudEvents defines a common set of context attributes that describe an event independently of its payload. This binding uses them to carry the five fields that C1.6 requires.

- **B2.1** Every event published by a service of the system MUST be a valid CloudEvent of version 1.0. The serialization and the transport remain free (C1.5).
- **B2.2** The five fields of C1.6 MUST be carried by CloudEvents context attributes as follows:

| Field required by C1.6 | CloudEvents attribute | Rule |
|---|---|---|
| Unique identifier | `id`, together with `source` | CloudEvents requires the pair `source` + `id` to be unique for each distinct event. That pair is the unique identifier of the event. |
| Type | `type` | The type named in the contract of the event (C1.2). |
| Version of the contract | `dataschema` | B2.3 |
| Time the fact occurred | `time` | B2.4 |
| Identity of the publishing service | `source` | B2.5 |

- **B2.3** `dataschema` is optional in CloudEvents. Under this binding it MUST be present. Its value MUST be a URI that identifies the contract of the event at one given version: two versions of a contract MUST NOT share the same `dataschema` URI. The version MAY also appear in `type`.
- **B2.4** `time` is optional in CloudEvents. Under this binding it MUST be present, and it MUST be the time the fact occurred, not the time the event was published. CloudEvents lets a producer fall back on another time when the time of the occurrence cannot be determined; this binding does not.
- **B2.5** `source` MUST identify the publishing service. Two services MUST NOT publish under the same `source`. A service that publishes under several `source` values MUST document them. An absolute URI SHOULD be used.

Note: CloudEvents lets an event that is sent again keep its `id`, and lets a consumer treat two events with the same `source` and `id` as duplicates. This is the mechanism C1.7 relies on.

### B3. i3X binding

i3X is an HTTP and JSON API through which a client explores an address space (namespaces, object types described in JSON Schema, relationship types and objects), reads the current and historical values of objects, subscribes to their changes and, where the server allows it, writes values. This binding uses it as the access API that C5.3 requires.

- **B3.1** The system MUST expose an i3X server that satisfies every requirement i3X 1.0 places on servers.
- **B3.2** The namespace of the common vocabulary (C2.6) MUST be exposed as an i3X Namespace with the same URI. The types of a named extension (C2.5) MUST be exposed in a Namespace of their own.
- **B3.3** Every type of the common vocabulary MUST be exposed as an i3X Object Type in that Namespace. i3X requires Object Type schemas to be expressed in JSON Schema: when the vocabulary is published in another format, the correspondence between the two MUST be documented.
- **B3.4** Every shared entity that the API serves under C5.3 MUST be exposed as an i3X Object whose type is the corresponding Object Type.
- **B3.5** The elementId of such an Object MUST be derived from the identifier of the entity (C2.4) by a documented rule. The rule MUST be deterministic and reversible: the same entity always has the same elementId, and the identifier of the entity can be recovered from it.
- **B3.6** The timestamp of the value of an Object SHOULD be the time of occurrence (C1.6) of the last event reflected in that value.
- **B3.7** References between shared entities SHOULD be exposed as i3X relationships.
- **B3.8** A service that exposes an i3X server for data it does not own is a service like any other: it MUST satisfy C1 to C5. In particular it MUST NOT read the database of another service (C2.3). It SHOULD build the data it serves from the events of the other services rather than by synchronous calls to them. Where it does call them, C1.3 and C1.8 apply: the calls are documented, and the server keeps answering when the services it calls are stopped.
- **B3.9** The Update methods of i3X are optional in i3X and are not part of this binding. Where they are offered, only the owner modifies the data (C3.3): a service that exposes them for data it does not own MUST pass each write to the owner.

Note on B3.1: in i3X 1.0, a server supports all the exploratory methods, the reading of current values, the history endpoint, and subscriptions with the sync delivery mode. Writing values and the streaming delivery mode are optional. A server whose platform keeps no history is still expected to answer the history endpoint, with a quality that says there is no data.

Note on B3.5: i3X requires an elementId to be unique across the whole address space of a server, types included. Identifiers under C2.4 may only be unique within one type of entity. Hence a rule rather than an equality. Where the identifiers are already unique across the system, the rule can be the identity.

Note on B3.8: each owner may expose an i3X server for its own data, or one dedicated service may expose a single server for the data of several owners. The second case is a facade, and B3.8 is written for it. Where several servers are exposed, B3.1 to B3.7 apply to each of them for the data it serves.

What this binding does not cover. i3X models objects and their values. It does not model commands or business transactions: starting a work order or closing a non-conformance is not the writing of a value. The binding therefore covers access to data, which is what C5.3 asks, and not the whole API of a service. It does not replace the events of C1: an i3X subscription tells a client that a value has changed; it is not a business event published under a contract. It does not replace the export of C5.2.

## 9. Checklist

| # | Question | Expected evidence |
|---|---|---|
| C1 | Are state changes published by their owner? | List of published, versioned event contracts |
| C1 | Is the main function of each service stated, with its synchronous dependencies? | For each service, its documented main function and the list of its synchronous dependencies on other services |
| C1 | Does a service keep working when another is stopped? | Test: stop one service, verify that the others still perform their documented main function |
| C1 | Can an event be identified and traced to its source? | Sample events showing identifier, type, contract version, occurrence time and publisher |
| C2 | Do contracts refer to a documented common vocabulary? | Published vocabulary, deviations from ISA-95 listed |
| C2 | Can a program read the vocabulary? | Vocabulary published in a machine-readable form, with its version and its namespace URI; deviations recorded in that same form |
| C2 | Is there a database shared between services? | Deployment diagram: one database per service |
| C3 | Can a service be upgraded on its own? | Upgrade procedure for one service without redeploying the others |
| C3 | What happens when a contract changes? | Versioning policy and support period |
| C4 | Is each service usable on its own? | Demonstration of one service deployed in isolation |
| C4 | Does adding a service require modifying the others? | A service added by subscription only |
| C5 | Can the customer export everything alone? | Documented full export, executable without the vendor |
| C5 | Can a client discover the vocabulary and read the shared entities through an API? | API documentation; a recorded session that lists the types of the vocabulary and reads shared entities |
| C5 | Does the customer choose the hosting? | Documented installation on a third-party infrastructure |
| C5 | What happens to the data when the customer leaves? | Contract terms and export procedure that remain valid after the contract has ended, with the documented period when the vendor hosts |
| B2 | If the CloudEvents binding is claimed: do events follow it? | Sample events that are valid CloudEvents 1.0 and carry `dataschema`, `time` and `source` as B2 requires |
| B3 | If the i3X binding is claimed: does the server follow it? | Report of the i3X conformance test suite on the server; the vocabulary namespace and its types visible on the server; the documented elementId rule |
| 7.6 | Is the claim accompanied by a manifest? | Manifest that validates against the published schema and lists the bindings claimed |

## 10. Examples

- **Satisfies all five**: an MES and a QMS from two different vendors. Each has its own database, publishes its events under versioned contracts in an ISA-95 vocabulary, and offers a full export. The QMS reacts to "part scrapped" without the MES knowing it exists. The ERP is connected through an adapter. The conformance claim comes with a manifest that lists the MES, the QMS and the adapter.
- **Does not qualify (two out of five at best)**: a monolithic MES plugged into a UNS. Data flows (C1 partly, C5 possibly), but the vocabulary is limited to a topic hierarchy (C2 no), and the functions cannot be deployed separately (C3 and C4 no).
- **Does not qualify**: a "modular" suite from a single vendor whose modules share one database. The modularity is commercial (C4 in appearance), but C2.3 and C3 are violated.
- **Does not qualify**: a monolithic MES that exposes an i3X API. Its data can be read in a standard way (C5.3), but nothing is published as events (C1 no) and the functions cannot be deployed separately (C3 and C4 no). A binding is a way to satisfy a requirement, not a substitute for the criteria.

## 11. Rationale

### 11.1 KORS and the Unified Namespace

A UNS is a single namespace, usually an MQTT broker organized along the ISA-95 hierarchy, where every system in the plant publishes and reads. It has become the reference for connecting machines, sensors and existing systems. It says nothing about how applications are built: a monolithic ERP, a closed MES and a spreadsheet can all be plugged into it. Data will flow; the applications remain what they were.

KORS places the constraint one level up, on the applications themselves. A UNS can serve as the transport of a KORS. The reverse has no meaning.

> The UNS answers "how do I bring my data together". KORS answers "how do I build production tools that never need to be integrated with one another".

### 11.2 KORS and i3X

i3X is a common API, defined by CESMII, for access to a platform of contextualized manufacturing data. A client explores namespaces, object types, relationship types and objects, reads current and historical values, and subscribes to changes. Its aim is portability: an application written against one platform works against another.

i3X describes how data is read once a platform holds it. It says nothing about how the applications that produce that data are built: which service owns which data, how services tell one another what happened, whether they can be deployed and replaced separately, whether the customer can export its data and choose its hosting. A monolithic MES can expose i3X and remain a monolith.

The two are complementary. KORS constrains how Level 3 applications are built; i3X standardizes how their data is read. A KORS can expose i3X, and section 8 says how. i3X alone does not make a KORS.

> The UNS answers "how do I bring my data together". i3X answers "how does an application read that data in the same way on every platform". KORS answers "how do I build production tools that never need to be integrated with one another".

### 11.3 Why a name

Every vendor already says "modular" and "open", and neither word commits to anything. A precise name with five criteria that a third party can check does commit: a system satisfies them or it does not.

Anyone may build a KORS and say so. This is intentional. The name is meant to become a shared reference, as "UNS" and "composable MES" have, not a mark defended in court.

## 12. Related work and what KORS owes to it

None of the individual properties required by KORS is new. Each has a name and a community that has carried it for years.

- **ISA-95 / IEC 62264** [IEC62264]: the vocabulary (Parts 2 and 4) and the publish/subscribe and request/response exchange model (Part 6, Messaging Service Model). B2MML is its XML implementation.
- **UNS (Unified Namespace)**, a term popularized by Walker Reynolds: event distribution across the whole enterprise, and the proof that a concept without a product can become a reference.
- **Asset Administration Shell and VDI/VDE 2193** [IEC63278] [VDI2193]: the idea of a common language made of a vocabulary, a message structure and interaction protocols.
- **Eclipse Arrowhead** [ARROWHEAD]: the minimal mandatory core through which autonomous systems find one another and cooperate.
- **PROSA and holonic architectures** [PROSA]: autonomous production entities that cooperate by messages.
- **Composable MES and Packaged Business Capabilities**: the decomposition of a production application into separately deployable capabilities, on top of a canonical data model.
- **Domain-Driven Design** [DDD]: the published language at the boundaries, the bounded context and the anti-corruption layer.
- **Self-Contained Systems and microservices** [SCS]: autonomous units with no shared database that prefer asynchronous communication.
- **MACH** [MACH]: an architecture label defined by a short list of principles rather than by a product.
- **O-PAS** [OPAS]: the method, with normative requirements and verifiable conformance.
- **i3X** [I3X]: a common API for access to contextualized manufacturing data, published with an executable conformance test suite. KORS uses it as an optional binding (section 8).
- **CloudEvents and AsyncAPI** [CLOUDEVENTS] [ASYNCAPI]: vendor-neutral ways to describe event envelopes and event-driven contracts. KORS uses CloudEvents as an optional binding (section 8).
- **Regulation (EU) 2023/2854 (Data Act)** [DATAACT]: the legal expression of the customer's right to access, export and move its data.

What KORS adds: the obligation to hold these properties together at the level of production applications, a name for that conjunction, and a definition that a third party can verify.

## 13. Security and safety considerations

This specification does not define security mechanisms. Opening contracts and data (C5) does not mean opening access: authentication, authorization per contract, network segmentation between IT and OT, and the protection of personal data remain the responsibility of each implementation and of the regulations that apply to it. A KORS is not a substitute for the safety functions of machines and control systems.

## 14. Open questions

- **Minimal core of the vocabulary**: which ISA-95 entities are mandatory? Proposal: equipment, material and lot, personnel, work order, process segment, non-conformance. C2.6 says in which form a vocabulary is published, not what it contains. A reference core is planned as a separate publication.
- **Use of ISA-95**: this specification cites the concepts and the parts of the standard without reproducing its text.
- **Test suite**: the manifest makes a claim readable by a program, not verified by one. An automatable test suite, such as the one i3X publishes for its API, remains to be defined.
- **Registry of extensions**: where named sector extensions (C2.5) are published and how their names are kept unique.
- **Registry of bindings**: bindings are defined in this document for now. Where later bindings are published, and how their names and versions are kept unique, is open.
- **Other bindings**: candidates include AsyncAPI for the description of event contracts (C1.2) and B2MML for the vocabulary (C2.6).
- **Governance**: see [GOVERNANCE.md](GOVERNANCE.md).

## 15. References

### Normative

- [RFC 2119] S. Bradner, *Key words for use in RFCs to Indicate Requirement Levels*, BCP 14, RFC 2119, March 1997. https://www.rfc-editor.org/rfc/rfc2119
- [RFC 8174] B. Leiba, *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*, BCP 14, RFC 8174, May 2017. https://www.rfc-editor.org/rfc/rfc8174
- [JSONSCHEMA] *JSON Schema*, Draft 2020-12. https://json-schema.org/draft/2020-12

The two references below are normative only for a system that claims the corresponding binding (section 8).

- [CLOUDEVENTS] CNCF, *CloudEvents*, version 1.0.2. https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md
- [I3X] CESMII, *i3X 1.0*: *Implementation Guide* and *RFC 001, Common API for Industrial Information Interface eXchange (i3X)*, 2026. https://github.com/cesmii/i3X/tree/1.0 (overview at https://www.i3x.dev)

### Informative

- [IEC62264] IEC 62264 / ANSI/ISA-95, *Enterprise-control system integration*, Parts 1 to 6, latest editions.
- [IEC63278] IEC 63278, *Asset Administration Shell for industrial applications*.
- [VDI2193] VDI/VDE 2193, *Language for I4.0 components*, Parts 1 and 2.
- [ARROWHEAD] Eclipse Arrowhead. https://arrowhead.eu
- [PROSA] H. Van Brussel, J. Wyns, P. Valckenaers, L. Bongaerts, P. Peeters, *Reference architecture for holonic manufacturing systems: PROSA*, Computers in Industry 37(3), 1998.
- [DDD] E. Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003.
- [SCS] Self-Contained Systems. https://scs-architecture.org
- [MACH] MACH Alliance. https://machalliance.org
- [OPAS] The Open Group, *O-PAS Standard (Open Process Automation Standard)*. https://www.opengroup.org/forum/open-process-automation-forum
- [ASYNCAPI] *AsyncAPI Specification*. https://www.asyncapi.com
- [DATAACT] Regulation (EU) 2023/2854 of the European Parliament and of the Council of 13 December 2023 (Data Act). https://eur-lex.europa.eu/eli/reg/2023/2854/oj

## 16. Attribution

© 2026 Sean Lamet and the KORS contributors. This document is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE). To reuse it, credit:

> KORS, Kernel for Operations and Resources System. Sean Lamet / Dekrow, 2026. https://github.com/dekrow-corp/kors, CC BY 4.0.

If you modify the text, say so, and do not present the modified text as the KORS specification.

The schemas in [schemas/](schemas/) are not covered by this license. They are licensed under the [Apache License, Version 2.0](schemas/LICENSE).
