# Changelog

All changes to the KORS specification are recorded here, most recent first.

## 0.2, 30 November 2026

The five criteria are unchanged. No requirement identifier of version 0.1 is renumbered or reused.

Requirements added:

- **C1.8** (new): each service MUST document its main function and every synchronous dependency it has on another service. This makes C1.3 testable; the text of C1.3 is unchanged. The checklist gains the corresponding evidence, and the isolation test now refers to the documented main function.
- **C2.6** (new): the common vocabulary MUST be published in a machine-readable, versioned form, under a namespace identified by a URI, and every deviation from the model it derives from MUST be recorded in that form. The format stays free; section 6 says so. The checklist gains the corresponding evidence.
- **7.6** (new): a conformance claim MUST be accompanied by a machine-readable manifest that conforms to the JSON Schema published in the repository, `schemas/kors-conformance.schema.json`.
- **7.7** (new): the manifest MUST list every binding claimed. A binding that is not listed is not claimed.

Conformance remains self-declared (7.4 is unchanged). A manifest that validates is well formed, not verified.

Requirements changed:

- **C5.3** (text changed, same identifier). The requirement that a documented access API MUST exist is kept. Added: as a minimum, the API MUST allow a client to discover the types of the common vocabulary and to read the shared entities. The SHOULD on following an open standard is kept; the example of i3X is replaced by a reference to the i3X binding. A note says that C5.3 does not prescribe which service serves the API. A second note says that a limit on what the API serves, such as a retention period, is documented with the API, while the export of C5.2 covers all the data. The checklist gains a row for C5.3. This change is stricter: a system whose API met C5.3 in 0.1 without offering type discovery and entity reads does not meet C5.3 in 0.2.

Sections added:

- **Section 8, Bindings** (new, normative). A binding is a named way to satisfy one or more requirements with an existing standard. No binding is required; a system that claims one MUST satisfy all its rules. New identifiers:
  - **B1.1 to B1.5**: bindings in general.
  - **B2.1 to B2.5**: CloudEvents binding for C1.6, with the correspondence between the five fields of C1.6 and the CloudEvents attributes `id`, `source`, `type`, `time` and `dataschema`.
  - **B3.1 to B3.9**: i3X binding for C5.3: the i3X capabilities expected, the vocabulary namespace, the elementId rule, and the rule for a service that exposes data it does not own.
- Section 3 defines "binding". Section 6 says that no binding is required.
- The former sections 8 to 15 are now sections 9 to 16. Section 7 keeps its number, so clauses 7.1 to 7.5 keep theirs. The only change to their text is the cross-reference in 7.3, which now points to section 9 (checklist).
- `schemas/`: JSON Schema of the conformance manifest and a fictional example. The schemas are licensed under Apache-2.0; the texts stay under CC BY 4.0.
- CONFORMANCE.md: rules for the manifest and for bindings, updated statement template.
- Rationale: new section 11.2, "KORS and i3X". "Why a name" becomes 11.3.
- Related work: O-PAS and i3X now have separate entries.
- Examples: the conforming example mentions its manifest; a new counter-example shows that exposing i3X does not make a monolith a KORS.
- Open questions: "Conformance tooling" is replaced by "Test suite", since the manifest is now required. Added: registry of bindings, other candidate bindings (AsyncAPI, B2MML). The minimal core of the vocabulary stays open and is planned as a separate publication.
- References: CloudEvents and i3X now point to the exact versions the bindings target, and are normative for a system that claims the corresponding binding.

## 0.1, 18 November 2026

First public version.

- Definition of KORS as an architecture property of production applications (ISA-95 Level 3).
- Five criteria: event-based communication, common vocabulary at the boundaries, autonomy, modular adoption, open data.
- Boundary section for non-KORS systems (ERP, machines, existing UNS).
- Conformance rules: all five criteria, self-declared, stated against a named version.
- Checklist, examples, rationale, and what KORS owes to related work.
