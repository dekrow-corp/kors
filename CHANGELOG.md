# Changelog

All changes to the KORS specification are recorded here, most recent first.

## 0.2, TODO(release)

The five criteria are unchanged. No requirement identifier of version 0.1 is renumbered or reused.

Requirements added:

- **C1.8** (new): each service MUST document its main function and every synchronous dependency it has on another service. This makes C1.3 testable; the text of C1.3 is unchanged. The checklist gains the corresponding evidence, and the isolation test now refers to the documented main function.
- **C2.6** (new): the common vocabulary MUST be published in a machine-readable, versioned form, under a namespace identified by a URI, and every deviation from the model it derives from MUST be recorded in that form. The format stays free; section 6 says so. The checklist gains the corresponding evidence.

## 0.1, 18 November 2026

First public version.

- Definition of KORS as an architecture property of production applications (ISA-95 Level 3).
- Five criteria: event-based communication, common vocabulary at the boundaries, autonomy, modular adoption, open data.
- Boundary section for non-KORS systems (ERP, machines, existing UNS).
- Conformance rules: all five criteria, self-declared, stated against a named version.
- Checklist, examples, rationale, and what KORS owes to related work.
