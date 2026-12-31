# NMITY · Fine Art

**Public taxonomy preview · In development**

Traditional fine-art workflows spanning painting, graphic arts, sculpture and installation. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart TD
  subgraph BlackCanvas[" "]
  P["NMITY · Fine Art"]
  P --> F0["Painting"]
  P --> F1["Graphic Arts"]
  P --> F2["Sculpture"]
  P --> F3["Mural & Sacred Art"]
  P --> F4["Scenography & Installation"]
  P --> F5["Presentation & Technical Reference"]
  F0 --> V1["Oil"]
  F0 --> V2["Acrylic"]
  classDef default fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef project fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef capability fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef department fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef tool fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef process fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef result fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef system fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  linkStyle default stroke:#FFCB47,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart LR
  subgraph BlackCanvas[" "]
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef project fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef capability fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef department fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef tool fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef process fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef result fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  classDef system fill:transparent,stroke:#FFCB47,color:#FFCB47,stroke-width:2px;
  linkStyle default stroke:#FFCB47,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Material evidence, brushwork, tool marks and spatial composition.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#FFCB47`. Graph nodes use a neutral dark surface, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
