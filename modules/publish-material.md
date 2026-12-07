# Publish Material

*From structured knowledge and reviewed creative content to reproducible, publication-ready books.*

[Back to Yellow Umbrella](../README.md)

## Purpose

Publish Material is a family of specialised modules for manuscript import and book compilation. It separates the content of a publication from its presentation, allowing structured material maintained in Notion to be assembled into finished books without manually laying out each publication variant.

The modules share typography and output conventions while retaining their own workflows, validation rules and rendering responsibilities.

## Three complementary tools

| Tool | Purpose | Output |
| --- | --- | --- |
| Book Review Importer | Split Markdown or plain-text manuscripts into ordered chapter parts and preview them before import | Structured manuscript records in Notion |
| Novel Compiler | Assemble a novel from book metadata, ordered prose, cover and supplementary texts | A5 PDF and Typst source |
| Väruld Material Compiler | Assemble illustrated RPG and worldbuilding publications from linked structured content | Illustrated PDF, printer-friendly PDF, watermarked demo PDF and EPUB |

## Väruld Material Compiler

This compiler supports NPC collections, flora and fauna collections, RPG adventures and country books. It resolves the selected publication's related content, illustrations, covers, special texts and publication metadata into a shared document model.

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

## Novel Compiler

The Novel Compiler retrieves an unpublished book and its related content, validates continuous chapter and part numbering and consistent chapter names, and compiles an A5 novel with cover, title page, copyright page, chapters and final text.

Both the generated Typst source and compiled PDF are retained. The compilation process does not edit the source records in Notion. EPUB support for novels is not yet implemented.

## Book Review Importer

The importer reads a Markdown or plain-text manuscript, splits it into ordered chapter parts and presents a preview before creating corresponding review records in Notion. This is a separate workflow from book compilation.

## Technical design

- **C# / .NET / WPF:** specialised modules within the Yellow Umbrella desktop workspace.
- **Notion REST API:** structured source content, publication relationships and asset metadata.
- **Markdig:** Markdown conversion for the publication compilers.
- **Typst:** external PDF typesetting and compilation engine.
- **Microsoft Automatic Graph Layout (MSAGL):** graph layout for RPG adventure structure diagrams.
- **Shared typography and document models:** reusable presentation conventions and consistent output variants.

These publication workflows do not require OpenAI. AI-assisted content creation takes place upstream in other modules; compilation operates on the material already stored in the knowledge base.

## What this module family demonstrates

- Separation of structured content from presentation.
- Validation before document generation.
- Reusable renderers and shared publication conventions.
- Multi-format publishing from a common source.
- Accessible illustration metadata and linked document navigation.
- Integration of external APIs, structured data and a typesetting engine.

This page describes the documented workflows of Publish Material within Yellow Umbrella, not a standalone software distribution.
