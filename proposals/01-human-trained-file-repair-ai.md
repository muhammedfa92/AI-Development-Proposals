# Human-Trained File Repair and Professional Software AI

## An open research proposal for paid human screen-recording demonstrations and verified practical skills

### The problem

General-purpose AI can explain how to use professional software, but it often has to rediscover practical solutions through repeated trial and error. The same file problems are solved independently by thousands of people, and their successful methods rarely become reusable machine knowledge.

### The proposal

Build an open system that learns from expert demonstrations of real file repairs and software operations. Instead of learning only from written instructions, train specialized models using paired original and corrected files, recorded repair actions, software context, parameters, failed attempts, and independently verified results.

Each contribution would help the system recognize similar problems and choose an appropriate solution for future users. The objective is to learn transferable repair and professional software skills, not merely memorize mouse coordinates or reproduce one person's workflow. The system should learn from ordinary productive work as well as file repairs: creating an engineering model from scratch, editing a video, processing an enterprise transaction, or completing a complex document.

### Pay professionals to teach AI by doing their work

A central proposal is for AI developers and model providers to establish a paid, voluntary human-demonstration program. Just as large language models learn from extensive collections of text, practical software models should learn from extensive collections of real, authorized screen-recorded work.

- Recruit experienced professionals, technicians, and skilled software users across industries and countries. Pay them fairly for recording approved work sessions or completing commissioned tasks in their field.
- Participants use the software they already know. They record the relevant application window while working on an approved task, including their decisions, intermediate steps, corrections, and final output. Optional spoken explanations or short annotations can clarify why they selected a tool or technique.
- Where permitted, collect synchronized application events, tool names, mouse actions, non-sensitive keyboard shortcuts, software versions, input and output files, and validation results. Video alone may not reveal the underlying file structure, hidden settings, or correctness of the result.
- Use both routine professional tasks and difficult troubleshooting examples. Commission additional demonstrations where the model has weak capabilities, and retain instructive failed attempts with appropriate labels.
- Compensate contributors per session, per hour, or per commissioned task, with transparent quality criteria and appropriate rates for specialist expertise. Do not penalize good-faith demonstrations of a difficult problem merely because an initial attempt fails.

The training program should be designed to scale to many professionals and many disciplines. A single professional might demonstrate a CAD assembly, another might edit a film sequence, and another might complete an SAP workflow. AI developers would fund this collection as an investment in practical training data. Participants could earn additional income by teaching the AI through work they already know how to perform.

The proposal does not require continuous workplace surveillance. A contributor chooses what to record and share, and ordinary employer or client work is eligible only with the necessary authorization.

### Example applications

- PDF and OCR: clean scan backgrounds, remove authorized unwanted marks, and preserve text, illustrations, and layout.
- CAD and engineering: create parts, sketches, assemblies, drawings, and simulations; repair invalid geometry, broken constraints, missing references, and surface defects while preserving dimensional accuracy. Examples include AutoCAD, SolidWorks, CATIA, Siemens NX, and FreeCAD.
- Video editing and montage: learn cutting, sequencing, transitions, color grading, sound synchronization, and rendering in applications such as Adobe Premiere Pro or DaVinci Resolve.
- SAP and enterprise software: learn authorized business workflows, inventory and procurement processes, reporting, and finance operations using training environments and synthetic or approved data.
- Documents: reconstruct paragraphs, tables, footnotes, and formatting.
- Spreadsheets: diagnose and repair formulas, references, and inconsistent data.
- Images and audio: restore damaged material and remove unwanted noise.
- Software: learn from verified bug fixes, tests, and failed repair attempts.

### Proposed architecture

1. Recruit and compensate consenting professionals for task-focused screen recordings; collect original, intermediate, and final files and synchronized action traces where permitted.
2. Validate the output using domain-specific tests and human review when needed.
3. Store reusable repair recipes with their applicability, limitations, and evidence.
4. Train specialized multimodal models using imitation learning from expert demonstrations, supervised learning on verified outputs, and carefully evaluated feedback. Learn to recognize defects and task states, select tools, predict parameters, plan action sequences, and generalize to unseen cases. Use reusable validated workflows where they are more reliable than repeated model inference.
5. Execute validated workflows through native file libraries, software APIs, or desktop automation tools such as Power Automate Desktop.
6. Compare outputs with the original and the user's requirements, preserving original files and supporting rollback. Escalate uncertain or destructive repairs for review.
7. Incorporate newly validated contributions into future datasets and model releases.

### Privacy, rights, and reliability

Contributions must be voluntary, fairly compensated, and properly licensed. Recording and training consent must be explicit, with clear compensation, data use, retention, access, and withdrawal terms. Record only the approved application or session; provide pause, preview, redaction, and deletion controls where applicable. Exclude credentials, private messages, personal records, confidential employer or client information, and trade secrets. Private or proprietary files must not be shared or used for training without permission from the relevant rights holders. Use sandboxed or synthetic enterprise data for demonstrations such as SAP transactions; do not capture real customer or financial records without appropriate authorization. Prefer synthetic, public-domain, or explicitly authorized examples for public datasets. Treat contributed actions as untrusted until validated, and require appropriate checks for engineering or other safety-critical work. Preserve native editable structures where possible rather than flattening every file into an image.

### First milestone

Start with a paid pilot involving skilled PDF/OCR users, CAD practitioners, and video editors, using approved screen recordings and paired original/final files. Establish a small PDF scan-cleaning benchmark containing authorized original/corrected pairs. Compare learned repair selection against existing image-processing methods and fixed workflows. Evaluate text preservation, image quality, layout integrity, runtime, and failure recovery on previously unseen files. Evaluate whether paid demonstrations improve task completion, accuracy, and generalization compared with documentation-only training and existing automation. Expand the data collection into CAD, video editing, enterprise applications, and other disciplines as the approach demonstrates reliability.

### Long-term vision

Create a shared ecosystem of practical machine knowledge in which verified human solutions become reusable automated skills. AI should learn how to perform professional work efficiently, not simply describe how it could be done.

This is a research and development proposal, not a claim that the system already exists or that the approach is wholly novel. Researchers, software developers, engineers, and domain experts are invited to discuss existing related work, contribute authorized examples, and build prototypes.
