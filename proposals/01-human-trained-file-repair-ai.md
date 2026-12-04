# Human-Trained File Repair AI

## An open research proposal for learning from verified human solutions

### The problem

General-purpose AI can explain how to use professional software, but it often has to rediscover practical solutions through repeated trial and error. The same file problems are solved independently by thousands of people, and their successful methods rarely become reusable machine knowledge.

### The proposal

Build an open system that learns from expert demonstrations of real file repairs and software operations. Instead of learning only from written instructions, train specialized models using paired original and corrected files, recorded repair actions, software context, parameters, failed attempts, and independently verified results.

Each contribution would help the system recognize similar problems and choose an appropriate solution for future users. The objective is to learn transferable repair skills, not merely memorize mouse coordinates or reproduce one person's workflow.

### Example applications

- PDF and OCR: clean scan backgrounds, remove authorized unwanted marks, and preserve text, illustrations, and layout.
- CAD and engineering: repair invalid geometry, broken constraints, missing references, and surface defects while preserving dimensional accuracy.
- Documents: reconstruct paragraphs, tables, footnotes, and formatting.
- Spreadsheets: diagnose and repair formulas, references, and inconsistent data.
- Images and audio: restore damaged material and remove unwanted noise.
- Software: learn from verified bug fixes, tests, and failed repair attempts.

### Proposed architecture

1. Collect opt-in human repair demonstrations, with original and repaired files and action traces where permitted.
2. Validate the output using domain-specific tests and human review when needed.
3. Store reusable repair recipes with their applicability, limitations, and evidence.
4. Train specialized models to recognize defects, select tools, predict repair parameters, and generalize to unseen cases.
5. Execute validated workflows through native file libraries, software APIs, or desktop automation tools such as Power Automate Desktop.
6. Compare outputs with the original and the user's requirements, preserving original files and supporting rollback. Escalate uncertain or destructive repairs for review.
7. Incorporate newly validated contributions into future datasets and model releases.

### Privacy, rights, and reliability

Contributions must be voluntary and properly licensed. Private or proprietary files must not be shared or used for training without permission. Prefer synthetic, public-domain, or explicitly authorized examples for public datasets. Treat contributed actions as untrusted until validated, and require appropriate checks for engineering or other safety-critical work. Preserve native editable structures where possible rather than flattening every file into an image.

### First milestone

Start with a small PDF scan-cleaning benchmark containing authorized original/corrected pairs. Compare learned repair selection against existing image-processing methods and fixed workflows. Evaluate text preservation, image quality, layout integrity, runtime, and failure recovery on previously unseen files. Expand into CAD and other file types only after the approach has demonstrated reliability.

### Long-term vision

Create a shared ecosystem of practical machine knowledge in which verified human solutions become reusable automated skills. AI should learn how to perform professional work efficiently, not simply describe how it could be done.

This is a research and development proposal, not a claim that the system already exists or that the approach is wholly novel. Researchers, software developers, engineers, and domain experts are invited to discuss existing related work, contribute authorized examples, and build prototypes.
