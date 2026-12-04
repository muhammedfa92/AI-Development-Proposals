# Configurable AI Agent Counts and Delegation

## Problem

A user may want to choose between a single AI agent for a simple task and multiple specialized agents for a complex project. Automatic delegation alone can make the cost, parallelism, and behavior difficult to predict.

## Proposal

Provide a user-facing control for the maximum number of agents that may be activated on a task. Offer an automatic mode as well as manual limits, including a single-agent mode. Where supported, allow the user to select the model or reasoning effort for the main agent and delegated agents separately.

## Proposed controls

- Maximum simultaneous agents and overall delegation budget.
- Automatic or manual delegation.
- Model and reasoning-effort choices for supported roles.
- A visible explanation of which agents are active, their responsibilities, and why they were invoked.
- Estimated and actual resource consumption, with warnings before unexpectedly expensive delegation.
- Ability to stop or reduce delegation without losing completed work.

## Expected benefit

Users could balance speed, quality, and resource consumption according to the task. The system should still enforce plan limits, platform capacity, tool permissions, and appropriate safety constraints. More agents should not be presented as a guarantee of higher quality or faster completion.

Status: product feature proposal.
