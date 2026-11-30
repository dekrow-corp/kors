# Stating KORS conformance

Conformance to KORS is self-declared ([SPEC.md, section 7](SPEC.md#7-conformance)). There is no certification body, no fee and no mark. What gives a claim its value is that anyone can check it against the evidence.

A claim has two parts: a statement that people read, and a manifest that programs read. Both say the same thing.

## Rules for a claim

A conformance claim:

1. names the version of the specification ("KORS 0.2");
2. states its scope: which services, in which deployment;
3. points to the evidence listed in the [checklist](SPEC.md#9-checklist);
4. lists every SHOULD requirement that is not satisfied, with the reason;
5. does not state or imply verification or endorsement by the authors of the specification;
6. is accompanied by a manifest that conforms to the published schema (clause 7.6);
7. lists in that manifest every binding it claims (clause 7.7).

There is no partial conformance. A system that satisfies four criteria out of five is not KORS, and "KORS-ready", "KORS-compatible" or "KORS-inspired" are not terms defined by the specification.

A single product can be described as "designed for KORS 0.2" if it satisfies every requirement that applies to an individual service. Conformance itself is a property of a deployed system.

## The manifest

The manifest is a JSON document that conforms to [schemas/kors-conformance.schema.json](schemas/kors-conformance.schema.json). It records:

- the version of the specification, the system, who declares and when;
- each service in scope: its vendor, its main function, its synchronous dependencies on other services (C1.8) and the contracts it publishes, with their versions;
- the external systems and the adapter of each;
- the common vocabulary: its namespace URI, its version and where its machine-readable form can be retrieved (C2.6);
- the bindings claimed;
- where the evidence can be consulted, criterion by criterion;
- the deviations from SHOULD requirements.

A fictional example is in [schemas/examples/mes-qms-erp.manifest.json](schemas/examples/mes-qms-erp.manifest.json).

Any JSON Schema validator that supports Draft 2020-12 can check a manifest against the schema. A manifest that validates is well formed. It is not verified: validation says nothing about whether the system does what the manifest says. Some rules cannot be expressed in the schema and are left to the reader, for example that a dependency or an adapter names a service that is listed.

## Bindings

A binding is a named way to satisfy one or more requirements with an existing standard ([SPEC.md, section 8](SPEC.md#8-bindings)). Version 0.2 defines two: `cloudevents` for C1.6 and `i3x` for C5.3.

- No binding is required. A claim with an empty list of bindings is a complete claim.
- A binding that is listed is claimed in full: the system satisfies every MUST and MUST NOT rule of that binding, and the unmet SHOULD rules are listed with the other deviations.
- A binding that is not listed is not claimed, even if the system uses the standard.

## Statement template

```markdown
# KORS conformance statement

- Specification version: KORS 0.2
- System: <name of the system or deployment>
- Declared by: <organization>, <date>
- Manifest: <link to the manifest>
- Services in scope: <list, with vendor for each>
- External systems and their adapters: <list>
- Common vocabulary: <namespace URI, version, link to the published form>
- Bindings claimed: <"none", or list among cloudevents, i3x>

## Services

| Service | Vendor | Main function | Synchronous dependencies |
|---|---|---|---|
| <name> | <vendor> | <main function> | <"none", or service and purpose> |

## Evidence

| Criterion | Evidence | Where to consult it |
|---|---|---|
| C1 Event-based communication | <list of event contracts, main function and dependencies of each service, isolation test> | <link> |
| C2 Common vocabulary | <machine-readable vocabulary, deviations from ISA-95> | <link> |
| C3 Autonomy | <per-service upgrade procedure, contract versioning policy> | <link> |
| C4 Modular adoption | <service deployed alone, service added by subscription> | <link> |
| C5 Open data | <export procedure, API documentation, hosting guide, exit terms> | <link> |

## Bindings

| Binding | Evidence | Where to consult it |
|---|---|---|
| <e.g. cloudevents> | <sample events> | <link> |
| <e.g. i3x> | <report of the i3X conformance test suite, elementId rule> | <link> |

## Deviations from SHOULD requirements

| Requirement | Deviation | Reason |
|---|---|---|
| <e.g. C2.2> | <description> | <reason> |
```

## Listing a statement

Published statements can be proposed for listing below by pull request. A listing records that a statement exists; it is not a verification.

| System | Declared by | Specification version | Statement |
|---|---|---|---|
| *None yet* | | | |
