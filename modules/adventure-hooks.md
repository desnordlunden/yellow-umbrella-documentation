# Adventure Hooks

*AI-assisted creation and quality assurance of structured adventure hooks for tabletop role-playing games.*

[Back to Yellow Umbrella](../README.md)

## Purpose

Adventure Hooks develops a basic adventure idea into a structured, finished hook. It is designed to work with publication-linked starter records in Notion rather than generating disconnected ideas without source material.

The module combines the original idea with publication context and a creative tarot spread, then evaluates and validates the generated result before writing it back to the knowledge base.

## Workflow

1. **Select foundation data.** Find a starter record marked Ready in Notion and reserve it by setting its status to Processing.
2. **Assemble creative context.** Combine the source text and publication information with a shared tarot spread containing card meanings, mood and palette/context.
3. **Generate the adventure hook.** Use OpenAI to produce the outline, setup, middle paths, endings, hook and title.
4. **Evaluate quality.** Decide whether the result should be kept, repaired or rebuilt.
5. **Validate.** Apply deterministic and editorial validation before accepting the result.
6. **Publish.** Create the Adventure Hook record in Notion and link it to its original source, publication and creative spread. If processing fails, restore the starter record to Ready.

```mermaid
flowchart TD
    A[Ready starter record] --> B[Reserve as Processing]
    B --> C[Source, publication and tarot context]
    C --> D[Generate structured adventure hook]
    D --> E[Quality evaluation]
    E -->|Keep| F[Deterministic and editorial validation]
    E -->|Repair or rebuild| G[Revise generated content]
    G --> F
    F -->|Success| H[Publish linked Adventure Hook]
    F -->|Failure| I[Restore source to Ready]
```

The diagram is a high-level representation; it does not prescribe the internal number of evaluation or revision attempts.

## What is generated?

| Element | Purpose |
| --- | --- |
| Outline | Overall structure of the adventure idea |
| Setup | Establishes the starting situation |
| Middle paths | Develops possible paths through the scenario |
| Endings | Provides possible conclusions |
| Hook | Presents the adventure opportunity |
| Title | Identifies the finished adventure hook |

## Quality assurance and recoverability

Generating text is only one part of the workflow. The module distinguishes AI-based quality evaluation from deterministic and editorial validation. A result can be accepted, repaired or rebuilt before publication.

Reservation status makes processing explicit. Restoring failed starter records to Ready allows work to be attempted again instead of leaving failed input permanently marked as in progress. Linking the generated record to its source, publication and spread preserves provenance.

## Technical design

The module is a feature component in the C#/.NET WPF workspace. Notion supplies starter records, publication relationships and creative spread data, and stores the generated adventure hook. OpenAI supplies text generation and quality evaluation. Shared Yellow Umbrella services provide model-selection policy and tarot rotation.

## What this module demonstrates

- AI generation from structured foundation data.
- Controlled creative variation through reusable contextual inputs.
- Multi-stage generation, evaluation and validation.
- Explicit workflow state and failure recovery.
- Traceable publication-linked outputs.

This page describes the module's documented workflow. It is not a standalone software distribution.
