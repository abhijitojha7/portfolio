# Project structure

This public portfolio is a dependency-free static site. It consumes one generated, sanitized data bundle and does not expose the private authoring repository.

![Public publication flow](project-structure.svg)

## Public-safe relationship map

```mermaid
flowchart LR
    Reviewed["Reviewed career/project content"] --> Boundary["Sanitizer + exporter"]
    Boundary --> Data["public-data/portfolio.json"]
    Data --> Shell["index.html + app.js + styles.css"]
    Shell --> Pages["GitHub Pages"]

    classDef input fill:#456b35,stroke:#b5e48c,color:#fff
    classDef boundary fill:#365bb8,stroke:#a9c5ff,color:#fff
    classDef data fill:#0c766f,stroke:#63e6be,color:#fff
    classDef site fill:#157a69,stroke:#8ef0d1,color:#fff
    class Reviewed input
    class Boundary boundary
    class Data,Shell,Pages data
```

## What each public folder/file does

| Path | Responsibility |
| --- | --- |
| `public-data/portfolio.json` | Generated, sanitized projects, architecture previews, decisions, notes, and profile content. |
| `public-data/manifest.json` | Checksums and publication inventory for the generated bundle. |
| `index.html` | Accessible static shell and section landmarks. |
| `app.js` | Browser behavior and rendering from `public-data/portfolio.json`. |
| `styles.css` | Responsive visual system, motion, reduced-motion rules, and layout. |
| `favicon.svg` | Public AO monogram asset. |
| `visitor-counter.js` | Optional aggregate-only visitor-count adapter; it does not expose visitor identity data. |
| `PROJECT_STRUCTURE.md` | This public-safe architecture explanation. |
| `project-structure.svg` | Companion visual diagram for the public publication path. |

## Privacy boundary

The public site does not contain private knowledge zones, source archives, raw resumes, internal paths, credentials, visitor identity records, or private dashboard routes. The browser reads only the generated `public-data` bundle.

The complete repository and local-tooling map remains private in the EngineeringPlatform repository.
