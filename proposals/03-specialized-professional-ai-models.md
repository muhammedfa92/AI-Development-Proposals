# Specialized AI Models for Professional Software

## Motivation

A general-purpose language model can provide instructions for many professional applications, but knowing documentation is different from having the practical expertise to produce correct, editable work. Repeated trial and error consumes time and computation, especially in technically demanding software.

## Proposal

Train specialized AI models or domain adapters to master professional tasks in CAD, engineering, Word processing, spreadsheets, PDF editing, audio, image editing, and other software. Combine a general reasoning model with domain-specific perception, tool use, and validation modules.

Instead of expecting one general model to rediscover every application workflow, develop and maintain a collection of expert capabilities that can be invoked when relevant.

## Training method

1. Establish a paid, voluntary demonstration program: recruit professionals and compensate them for task-focused screen recordings of authorized work in CAD, engineering, video montage, SAP, office applications, and other specialized software. AI developers and model providers finance the collection. See [Human-Trained File Repair and Professional Software AI](01-human-trained-file-repair-ai.md) for the detailed contributor program.
2. Record the task, screen session, input file, software version, actions, intermediate state, parameters, intended output, and verified result. Where authorized, synchronize screen video with application event logs and collect optional expert explanations. Use approved tasks or training environments rather than unrestricted recording of confidential work.
3. Include successful solutions, unsuccessful attempts, and explanations of why alternative methods fail.
4. Train models to diagnose problems, choose the correct operation, execute through a supported API or interface, and validate the native output.
5. Evaluate generalization across software versions, unfamiliar files, languages, and alternative applications.

## Architecture

A general planning model decomposes the request and delegates domain work to a specialized model. The specialist uses native APIs or validated workflows when available. Independent checks evaluate the result; ambiguous or high-risk operations require expert review. Low-cost deterministic operations should run without unnecessary language-model inference.

## Example benchmarks

- CAD: preserve dimensions, constraints, geometry, feature history, and editable assemblies.
- Word processing: preserve content, styles, paragraph structure, pagination, and footnotes.
- Excel: preserve formulas, references, units, data integrity, and charts.
- Audio and images: measure restoration quality while preserving intended signal and detail.
- PDF/OCR: improve readability while preserving original wording and layout.

## Paid expert demonstrations as a scalable training source

A model provider can commission sessions in areas where its AI performs poorly, compensating contributors per hour or task at transparent rates appropriate to their expertise. Professionals can demonstrate both ordinary end-to-end workflows and difficult problems. Training should combine the observed actions with native file structure and independently validated outcomes rather than assuming that a visually plausible screen recording is sufficient evidence of correctness. Contributors must control what is recorded and shared, and employer, client, or other rights-holder authorization is required when relevant. Recording sensitive credentials or confidential business data is excluded; enterprise workflows can instead use realistic synthetic datasets.

## From assistance to full-task execution

Authorized user feedback, screenshots, software interactions, and before-and-after files are complementary learning signals. Paid professional demonstrations add the missing end-to-end action sequences: interpreting requirements, setting up a project, operating tools, correcting errors, validating the result, and delivering the finished work. Combine these signals with practice in controlled software environments to develop transferable skills rather than merely reproduce recorded clicks.

The objective is to complete entire professional tasks with minimal unnecessary user intervention, not just recommend the next action. Evaluate complete native deliverables, correctness, adaptability to new tasks, and recovery from unexpected errors. Preserve user permissions and appropriate human review for consequential decisions. See [the full training proposal](01-human-trained-file-repair-ai.md) for the combined learning approach.

## Long-term vision

Give AI the equivalent of practical professional training rather than relying solely on broad textual knowledge. Combine domain expertise with shared, verified solutions so users receive reliable finished work, not just instructions.

Status: research proposal. Training data must be opt-in, authorized, and appropriately licensed; no claim of novelty or existing implementation.
