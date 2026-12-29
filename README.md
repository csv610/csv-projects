# CSV Projects — Project Portfolio

A central guide to the public repositories of Chaman Singh Verma (csv610). Entries are ordered alphabetically, irrespective of subject. This catalogue is being expanded incrementally; it is not yet a complete inventory. Descriptions are based on repository documentation, not independent testing. Third-party implementations and ports retain their original attribution.

## Project index — by subject

Project numbers correspond to the alphabetical detailed descriptions below. Categories will expand as more repositories are reviewed.

### Mathematics
- 1. [abel_prize_book](#1-abel_prize_book)

### Artificial intelligence
- 2. [AIDebator](#2-aidebator)
- 6. [ByzantineLLM](#6-byzantinellm)

### Computational geometry and graphics
- 3. [ANN](#3-ann)
- 7. [CDT](#7-cdt)
- 8. [Cinolib](#8-cinolib)
- 9. [CompGeom](#9-compgeom)
- 10. [CorkBool](#10-corkbool)

### Research utilities
- 4. [ArxivPapers](#4-arxivpapers)

### Classification pending
- 5. [BairdScienceQA](#5-bairdscienceqa)

## 1. abel_prize_book
[Repository](https://github.com/csv610/abel_prize_book) | Mathematics education

A guide to Abel Prize laureates and their mathematical breakthroughs, covering 2003–2024 according to the README. Includes biographies, accessible explanations, applications, research questions and exercises.

**Strengths:** Connects mathematical history, concepts and applications in a structured pedagogical format. **Limitations:** Does not cover awards after 2024; not a substitute for original research papers. **Audience:** Students, science writers and mathematics enthusiasts.

![Book cover](https://raw.githubusercontent.com/csv610/abel_prize_book/main/frontcover.png)

## 2. AIDebator
[Repository](https://github.com/csv610/AIDebator) | AI research

Orchestrates multi-round debates among language models with organizer, supporter, opposer and judge roles, using LiteLLM for provider integration.

**Strengths:** Configurable participants, argument validation and scoring. **Limitations:** Model judgments are not independent proof of factual accuracy; results depend on model and scoring choices. **Audience:** AI researchers and developers.

```mermaid
flowchart LR
 A[Topic] --> B[Organizer]
 B --> C[Supporter]
 B --> D[Opposer]
 C --> E[Judge]
 D --> E
 E --> F[Debate evaluation]
```

## 3. ANN
[Repository](https://github.com/csv610/ANN) | Computational geometry

Modernized C++ port of the approximate nearest-neighbor library originally developed by Sunil Arya and David Mount.

**Strengths:** RAII wrapper, dimensional type safety and documented memory-management fixes. **Limitations:** Approximate queries need not return exact neighbors; performance and safety claims have not been independently tested here. **Audience:** Spatial computing and C++ developers.

## 4. ArxivPapers
[Repository](https://github.com/csv610/ArxivPapers) | Research utilities

Python library for searching arXiv, retrieving metadata and downloading PDFs.

**Strengths:** Batch operations, validation, retries, logging and documented unit tests. **Limitations:** Depends on arXiv availability and rate limits; does not establish scientific validity of retrieved papers. **Audience:** Researchers and automation developers.

## 5. BairdScienceQA
[Repository](https://github.com/csv610/BairdScienceQA)

Documentation review pending: README.md was not accessible. Purpose, strengths, limitations and audience remain unverified.

## 6. ByzantineLLM
[Repository](https://github.com/csv610/ByzantineLLM) | AI research

Experimental blind-consensus framework in which LLM participants independently propose answers and rank anonymized responses for final evaluation.

**Strengths:** Separates initial generation from peer ranking; supports research into adversarial agents. **Limitations:** Consensus does not guarantee truth or formal Byzantine fault tolerance; ranking costs grow quadratically with participant count. **Audience:** Multi-agent AI researchers.

```mermaid
flowchart LR
 Q[Question] --> N[Independent model proposals]
 N --> A[Anonymization]
 A --> R[Peer rankings]
 R --> J[Final evaluation]
```

## 7. CDT
[Repository](https://github.com/csv610/CDT) | Geometry processing

Implementation of constrained Delaunay tetrahedrization based on research by L. Diazzi, D. Panozzo, A. Vaxman and M. Attene.

**Strengths:** Research-backed algorithm, multiple mesh input formats and CMake build. **Limitations:** Input must meet algorithm requirements; additional Steiner points may be introduced. **Audience:** Meshing and simulation researchers.

![Tetrahedrization example](https://raw.githubusercontent.com/csv610/CDT/main/teaser_img.png)

## 8. Cinolib
[Repository](https://github.com/csv610/Cinolib) | Geometry processing

Modernized distribution of Marco Livesu's C++ polygonal and polyhedral mesh processing library.

**Strengths:** Unified mesh abstractions, top-level CMake build and documented headless testing infrastructure. **Limitations:** Requires C++ development environment; platform compatibility and test results not independently verified. **Audience:** Geometry researchers and engineers.

## 9. CompGeom
[Repository](https://github.com/csv610/CompGeom) | Computational geometry

Python library and command-line suite covering geometric primitives, polygon algorithms, spatial analysis and mesh processing.

**Strengths:** Broad coverage spanning geometric predicates, convex hulls, triangulation and mesh topology. **Limitations:** Numerical robustness and performance across arbitrary inputs have not been independently established. **Audience:** Students, researchers and geometry developers.

## 10. CorkBool
[Repository](https://github.com/csv610/CorkBool) | Geometry processing

C++20 triangle-mesh Boolean operations using GMP-based exact arithmetic.

**Strengths:** Exact arithmetic, modern API, error reporting and benchmark suite. **Limitations:** Requires GMP and a compatible compiler; malformed mesh handling is subject to documented input requirements. **Audience:** CAD, modeling and geometry-processing developers.

---

Consult each repository for current installation instructions, licensing, attribution and project-specific details.
