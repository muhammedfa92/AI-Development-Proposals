# AI Agents and Reusable Automation Workflows

## Motivation

Desktop automation becomes unnecessarily complicated when a script must rediscover window focus, button locations, page navigation, timing, and error recovery for each task. An AI agent can reason about these problems, but using a large model for every click is expensive and may be unreliable.

## Proposal

Combine AI planning and learning with deterministic automation engines such as Power Automate Desktop, AutoHotkey, Python, native file libraries, and application APIs. Once a workflow has been successfully developed and verified, save it as a reusable skill instead of generating it again for every user.

## Proposed system

- A planning agent interprets the user's request, identifies the best application or API, and looks for native batch operations before choosing an execution strategy.
- An execution layer runs the verified workflow, using structured accessibility controls, application APIs, or carefully constrained desktop automation.
- A verification layer checks preconditions, intermediate state, the actual output, and whether the user's requirements have been met.
- A recovery agent intervenes only when a verified workflow fails or an unfamiliar situation appears.
- A versioned workflow registry records parameters, compatibility, validation evidence, known failure conditions, and rollback instructions.

## Illustrative example: PDF scan preprocessing

A user requests two image corrections on seven nonconsecutive pages. A naive workflow jumps to each page and applies both corrections, creating fourteen Apply operations and repeated tool switching. If the software supports noncontiguous selection and both corrections can safely be applied to that selection, a planning agent should test that native batch method first. It could then reduce the interaction overhead to two Apply operations, while still verifying that only the requested pages were affected.

The system should favor native batch operations and APIs over simulated clicks, without assuming that every tool supports batching.

## Learning from use

With explicit permission, record the successful workflow and its verification results. Reuse it for future tasks with compatible conditions; adapt and retest it when software changes. Contributions must be screened for malicious actions, private information, and destructive side effects. Allow users to keep their workflows entirely local.

## Evaluation

Measure successful task completion, output fidelity, elapsed time, AI inference cost, number of UI actions, recovery rate, and unintended modifications. Test across software versions and configurations. Always preserve originals where appropriate and provide a clear stop condition.

## Long-term vision

AI provides understanding and adaptation; automation provides efficient execution; verified workflows provide reusable practical experience.

Status: open engineering proposal, not a released implementation.
