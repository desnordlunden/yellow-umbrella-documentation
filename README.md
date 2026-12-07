# Yellow Umbrella

**A modular Windows desktop workspace for creative production, structured knowledge management, AI-assisted workflows and publishing.**

Yellow Umbrella brings together specialised tools for creating, maintaining, illustrating, backing up and publishing content. Rather than moving between disconnected scripts and applications, the user can organise tools into configurable workspace tabs and run related workflows side by side.

The application was developed around the needs of **Väruld**, a fictional world with its own characters, cultures, locations, stories and role-playing publications. Most content-oriented modules currently use Väruld's structured knowledge, but the desktop host itself is content-agnostic.

## What does Yellow Umbrella do?

Yellow Umbrella connects structured source material, creative tools, human review and publication workflows in one desktop environment.

| Area | Examples |
| --- | --- |
| Creative development | Character and NPC generation, locations, adventure hooks, flora and fauna, dialogue and illustrated objects |
| Visual and musical identity | Image creation, color palettes, musical identities and Suno-ready music prompts |
| Writing and editorial work | Novel writing with continuity context, style checking and AI-assisted editing |
| Knowledge management | Notion metadata maintenance, backups, image classification and adventure structure diagrams |
| AI quality assurance | Prompt testing across models, deterministic output checks and semantic evaluation |
| Retrieval-augmented generation (RAG) | Local corpus export, chunking, embeddings, hybrid retrieval and verification |
| Publishing | Compilation of novels into PDF and Väruld publications into PDF and EPUB |
| Audio production | Generation of narrated Stories from Väruld podcast episodes |

## Example modules

Explore selected workflows in more detail:

- [Väruld Image Creator](modules/varuld-image-creator.md) — context-aware image planning, controlled creative variation, illustration review and publication-ready assets.
- [Adventure Hooks](modules/adventure-hooks.md) — structured AI generation of RPG adventure hooks, quality evaluation, validation and recoverable publication workflows.
- [Väruld Material Compiler](modules/varuld-material-compiler.md) — structured content, asset validation, reusable document models and automated PDF and EPUB publishing.

## Why build a modular workspace?

Creative production involves more than generating text. It also requires consistency with existing material, editorial decisions, reliable storage, reusable assets and repeatable publication processes.

Yellow Umbrella addresses these needs by keeping individual workflows separate while sharing common services and presenting them through one configurable desktop shell.

The goal is not to replace the creator. It is to reduce repetitive work and make creative decisions easier to carry through from source material to finished publications.

## From structured knowledge to published material

A representative creative production workflow is:

1. **Foundation data** — establish the basic structured information in Notion.
2. **AI-assisted generation** — develop content from the foundation data, taking relevant world context and the selected creative palette into account.
3. **Review and validation** — review the generated material and validate it against the established context and requirements.
4. **Quality and style checks** — assess consistency, writing quality and adherence to the intended style.
5. **Illustrations** — create visual assets that complement the reviewed content and its creative palette.
6. **Publication** — compile the finished text and illustrations into a PDF.

The publication compiler supports illustrated, printer-friendly and watermarked demo PDFs as well as EPUB. It validates required content and assets and uses a shared document model across output variants.

## Technical architecture

Yellow Umbrella is a C# application targeting .NET 10 and Windows, with WPF for the desktop interface.

```mermaid
flowchart TD
    A[WPF desktop host] --> B[Workspace and component contracts]
    B --> C[Independent feature modules]
    C --> D[Shared services and policies]
    D --> E[Notion API]
    D --> F[OpenAI API]
    D --> G[Prompt Seeds API]
    C --> H[ElevenLabs integration]
    C --> I[Local RAG and SQLite]
    C --> J[PDF and EPUB publishing]
```

- **Desktop host:** manages the component catalogue and composition of the application.
- **Workspace:** manages tabs, movable and resizable components, layout persistence and lazy creation of module views.
- **Component contracts:** allow feature modules to integrate with the workspace without depending on its implementation.
- **Shared services:** centralise common external API connections, model-selection policies and schema identifiers.
- **Feature modules:** own their specific workflows, domain interpretation, documentation and tests.

The separation keeps the shell independent of the creative domain and allows individual modules to evolve without turning the entire application into one tightly coupled workflow.

## AI integration and evaluation

AI is used as a component of larger workflows, not as the only source of information. Modules can combine structured context from Notion with human-curated creative input from [Prompt Seeds API](https://github.com/desnordlunden/prompt-seeds-documentation).

For example, the NPC generator uses contextual information about culture, locations, professions and related groups, followed by generation, evaluation and validation steps.

The GPT Model Prompt Tester runs prompt cases across selected text models. It checks structured output contracts, including JSON and length constraints where specified, and uses a separate semantic evaluation to assess whether content requirements are satisfied.

## Local retrieval-augmented generation

The Väruld RAG module builds a local retrieval corpus from structured Notion content. It uses local embeddings and a SQLite hybrid index combining lexical search and semantic similarity. Retrieval preserves source and section information for traceability.

Index updates reuse compatible embeddings for unchanged content and verify a staged index before replacing the active version. A failed or cancelled update retains the previous successful index.

The module also supports experimental planned retrieval with a local language model and fallback to direct hybrid search. This is a local capability; a public RAG API or MCP service is not claimed to be available.

## Technology

| Technology | Role |
| --- | --- |
| C# / .NET 10 / WPF | Desktop application and modular architecture |
| Notion API | Structured content and metadata |
| OpenAI API | Text and image generation, evaluation and editing |
| Prompt Seeds API | Human-curated creative ingredients |
| ElevenLabs | Narrated podcast audio |
| SQLite / FTS5 / local embeddings | Local hybrid retrieval |
| Typst / Markdig | Publication rendering and Markdown processing |
| Automated tests and Git hooks | Local build and test verification |

## Project status

Yellow Umbrella is an actively developed personal software project. This repository presents its purpose, capabilities and architectural approach. It is public documentation, not the application source code or a software distribution.

The project demonstrates how modular desktop software, structured content, AI integration, retrieval and publishing can work together in a practical creative production environment.

Developed by Désirée Nordlund.
