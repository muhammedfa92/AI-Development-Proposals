# AI-Developed Open-Source Professional Software

## Motivation

AI systems are increasingly capable of generating and maintaining code, but they frequently rely on existing applications, limited file libraries, and fragile graphical-interface automation to perform professional work. A user should not have to accept reduced fidelity or incomplete features merely because an AI cannot operate the appropriate professional tools.

## Proposal

Establish long-term, collaborative development programs for open-source professional applications that AI can operate directly. Recruit experienced software engineers and domain experts, including people with years of experience developing document editors, spreadsheets, engineering tools, and media applications. Combine their expertise with AI-assisted implementation, testing, documentation, and maintenance.

The objective is not to reproduce proprietary code or assume that existing open-source projects are inadequate. It is to build on compatible, appropriately licensed projects and close important capability gaps through sustained engineering investment.

## Priority areas

- Word processing and publishing: native document structure, styles, typography, footnotes, tables, pagination, and multilingual bidirectional text.
- Spreadsheets: reliable formula engines, charts, data models, imports, and native editable output.
- CAD and engineering: parametric modeling, sketches, assemblies, drawing standards, geometry kernels, and simulation integration.
- Audio, video, and image editing: precise, non-destructive operations with professional export options.
- PDF and document restoration: object editing, scan correction, OCR integration, and preservation of layout.

## AI-ready design

Every operation should have a documented programmatic interface, meaningful error messages, transactional undo where practical, and predictable input/output contracts. The graphical interface and the API should share the same underlying capabilities, so that AI agents do not have to emulate thousands of mouse clicks.

## Implementation and evaluation

Start with existing projects and identify missing high-value operations using expert review and real, authorized task benchmarks. Develop small modules with regression tests, then integrate them into complete applications. Evaluate output fidelity, standards compatibility, reliability, accessibility, performance, and interoperability. Use human review for complex engineering and other high-consequence tasks.

Respect software licenses, intellectual property, security, and contributor consent. Do not equate professional quality with passing a handful of demonstrations.

## Long-term vision

AI should help develop the tools it needs to perform professional work accurately, instead of repeatedly rebuilding incomplete substitutes for them. The resulting software should benefit ordinary users and developers as well as AI systems.

Status: open research and development proposal; not an implemented product.
