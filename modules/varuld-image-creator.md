# Väruld Image Creator

*An AI-assisted illustration workflow for consistent, publication-ready fantasy world imagery.*

[Back to Yellow Umbrella](../README.md)

## Purpose

Väruld Image Creator turns structured world information into illustrations that belong to a specific subject and publication. Instead of asking an image model to invent an entire scene from a short prompt, the module builds an editable image plan from established information, visual guidance, controlled creative variation and optional user-provided text and/or images.

It supports character portraits (NPCs), locations, countries, flora and fauna, free compositions, physical items and player handouts.

## Workflow

1. **Select the subject and publication.** Read relevant source information from Notion.
2. **Resolve context and palette.** Combine subject, country, publication and palette guidance as appropriate for the illustration type.
3. **Introduce creative variation.** Retrieve one creative draw from the [Prompt Seeds API](https://github.com/desnordlunden/prompt-seeds-documentation). Mood and dynamics can influence framing, movement, rhythm, lighting and atmosphere, without overriding established facts or the publication palette.
4. **Add optional input.** Supply additional text, reference images, or both to guide the illustration.
5. **Generate the image plan.** Use AI to combine the available inputs into an editable image plan that can be reviewed and refined before image generation.
6. **Generate and review.** Generate or edit the image using OpenAI. Approve the result before saving it as a PNG.
7. **Publish the asset.** Store the illustration in Notion with alt text, illustration type, a unique placement key and links to the publication and relevant subject.

```mermaid
flowchart TD
    A[Structured subject data] --> P[AI image plan generation]
    B[World context and palette] --> P
    C[Prompt Seeds mood and dynamics] --> P
    U[Optional user input: text and/or images] --> P
    P --> D[Editable image plan]
    D --> E[Image generation and editing]
    E --> F{Approved?}
    F -->|Needs refinement| D
    F -->|Yes| G[Save PNG and publish to Notion]
    G --> H[Illustration available for publication]
```

## Context is not equally important everywhere

The module applies different rules depending on the illustration type.

| Illustration type | Guidance |
| --- | --- |
| NPC | Profession guidance takes priority for the activity, tools, materials and immediate workspace. Titles influence authority and social presentation. Country and location context fill unspecified details without replacing the profession-led activity. |
| Physical items and player handouts | Use their explicit illustration instructions rather than adding unrelated contextual material. |
| Flora and fauna | Use a dedicated natural-history plate workflow. |
| Mixed-media compositions | Vary the main photograph's safe page region and rotation rather than repeatedly using the same placement. |

This separation is important: an illustration should reflect the intended subject, not merely the associations an AI model makes with its surroundings.

## Technical design

The module is a WPF component in the Yellow Umbrella desktop workspace. It uses Notion for structured source material and illustration records, OpenAI for AI-assisted image plan generation, image generation, editing and alt text, and Prompt Seeds for controlled creative variation. Shared services provide model-role selection and Prompt Seeds access.

The approved image and its metadata become reusable publication assets. The publication relationship and placement key allow downstream publishing workflows to identify the intended illustration without relying only on its filename.

## What this module demonstrates

- Context-aware multimodal AI integration.
- Separation of established facts, visual identity and creative variation.
- Human review between generation and publication.
- Structured asset management and accessibility metadata.
- Different generation policies for different content types.

This page describes the module's documented workflow. It is not a standalone software distribution.
