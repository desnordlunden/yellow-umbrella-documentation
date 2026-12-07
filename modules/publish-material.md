# Väruld Material Compiler

*From structured knowledge and reviewed creative content to reproducible, publication-ready books.*

[Back to Yellow Umbrella](../README.md)

## Purpose

Väruld Material Compiler assembles illustrated RPG and worldbuilding publications from structured content maintained in Notion. It separates content from presentation, allowing finished books to be produced in several formats without manually laying out each publication variant.

## Supported publications

The compiler supports NPC collections, flora and fauna collections, RPG adventures and country books. It resolves the selected publication's related content, illustrations, covers, special texts and publication metadata into a shared document model.

### Workflow

1. **Select the publication.** Read its identity, type and publication metadata from Notion.
2. **Resolve content and assets.** Collect related records, illustrations and other material required by the publication type.
3. **Validate.** Check the selected publication and assets. Missing or ambiguous required assets stop the export. Informative images require alternative text.
4. **Build the document model.** Normalise structured content and apply publication-specific rendering rules and shared typography.
5. **Render publication variants.** Generate the illustrated, printer-friendly and watermarked demo PDFs and EPUB from the shared model.

```mermaid
flowchart TD
    A[Structured content in Notion] --> D[Resolve publication material]
    B[Illustrations and visual assets] --> D
    C[Publication metadata] --> D
    D --> E{Content and asset validation}
    E -->|Missing or ambiguous assets| F[Stop export and correct source]
    F --> D
    E -->|Valid| G[Shared document model]
    G --> H[Illustrated PDF]
    G --> I[Printer-friendly PDF]
    G --> J[Watermarked demo PDF]
    G --> K[EPUB]
```

### Different formats, one source

The illustrated edition retains the visual presentation of the publication. The printer-friendly edition omits decorative backgrounds and uses explanatory pages in place of full-page images. The demo PDF includes a watermark.

The compiler also creates structure diagrams for RPG adventures. Country books and collections reuse standalone renderers for linked content rather than implementing the same presentation rules independently.

Relationships in the underlying content become useful navigation in the final publication. For example, a physical object linked to a character can appear under that character's equipment with a clickable reference to the object's description. PDF references include the relevant page; EPUB links point to the object's section.

Illustration metadata from workflows such as [Väruld Image Creator](varuld-image-creator.md) supports the selection, placement and accessibility of visual assets.

## Technical design

- **C# / .NET / WPF:** a specialised module within the Yellow Umbrella desktop workspace.
- **Notion REST API:** structured source content, publication relationships and asset metadata.
- **Markdig:** Markdown conversion for publication rendering.
- **Typst:** external PDF typesetting and compilation engine.
- **Microsoft Automatic Graph Layout (MSAGL):** graph layout for RPG adventure structure diagrams.
- **Shared typography and document models:** reusable presentation conventions and consistent output variants.

This compilation workflow does not require OpenAI. AI-assisted content creation takes place upstream in other modules; compilation operates on the material already stored in the knowledge base.

## What this module demonstrates

- Separation of structured content from presentation.
- Validation before document generation.
- Reusable renderers and shared publication conventions.
- Multi-format publishing from a common source.
- Accessible illustration metadata and linked document navigation.
- Integration of external APIs, structured data and a typesetting engine.

This page describes the documented workflow of Väruld Material Compiler within Yellow Umbrella, not a standalone software distribution.
