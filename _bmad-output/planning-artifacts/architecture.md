---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments: [prd.md]
workflowType: architecture
project_name: MudBlazor.Charts
user_name: Itsichlis001
date: 2026-02-09
lastStep: 8
status: complete
completedAt: 2026-02-09
---

# Architecture Decision Document

_This document defines the technical architecture for the MudBlazor.Charts customization guide — a Blazor-based documentation project with live, runnable chart examples._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**
40 FRs organized across 8 capability areas: Content Structure & Navigation, Color Customization, Text & Label Customization, CSS Styling, SVG & Custom Graphics, Chart Configuration, Responsive & Layout, Theme Integration, and Code Examples.

The FRs define a documentation guide with working code examples, not a traditional application. The architectural implication is that every example must compile, render, and be independently verifiable. This drives the architecture toward a real Blazor project that serves as both the example source and the live demo.

**Non-Functional Requirements:**
- **Accuracy:** All code examples must compile against MudBlazor 8.x / .NET 9
- **Maintainability:** Modular structure for per-chart-type updates
- **Usability:** Copy-paste-ready, self-contained examples
- **Accessibility:** Contrast ratio guidance, ARIA patterns

**Scale & Complexity:**
- Primary domain: Blazor / .NET documentation
- Complexity level: Medium — not a complex system, but requires precision across 8 chart types with many properties each
- Estimated architectural components: ~15 (8 chart sections + cross-cutting concerns + project infrastructure)

### Technical Constraints & Dependencies

- **MudBlazor 8.x** — all examples must target the latest stable release
- **.NET 9** — Blazor syntax and project structure must use current SDK
- **SVG rendering** — MudBlazor charts render as SVG; CSS examples must target SVG elements correctly
- **Component isolation** — Blazor's CSS isolation with `::deep` is required for chart styling
- **Dual hosting** — Examples must work in both Blazor Server and Blazor WebAssembly

### Cross-Cutting Concerns Identified

- Consistent example formatting across all 8 chart types
- Theme integration patterns that apply to all charts
- CSS class documentation that stays current with MudBlazor's rendered output
- Version compatibility tracking when MudBlazor releases updates

---

## Starter Template Evaluation

### Primary Technology Domain

**Blazor Web Application** — this is a .NET Blazor project that serves as both:
1. A live demo site (interactive chart examples)
2. The source of truth for all code examples in the guide

### Selected Starter: .NET 9 Blazor Web App Template

**Rationale:** The standard `dotnet new blazor` template provides the cleanest foundation for a MudBlazor project. No need for heavier frameworks — the project is a documentation site, not a SaaS product.

**Initialization Command:**

```bash
dotnet new blazor -n MudBlazor.Charts -f net9.0 --interactivity Auto
cd MudBlazor.Charts
dotnet add package MudBlazor
```

**Architectural Decisions Provided by Starter:**

- **Language & Runtime:** C# / .NET 9 with Razor components
- **Rendering:** Interactive Auto (Server + WebAssembly hybrid)
- **Build Tooling:** MSBuild / `dotnet` CLI
- **Project Structure:** Standard Blazor layout with `Components/`, `wwwroot/`

---

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
1. Project type: Blazor Web App with Interactive Auto rendering
2. MudBlazor integration approach
3. Content organization strategy (by chart type)
4. Example isolation pattern

**Important Decisions (Shape Architecture):**
5. CSS strategy for examples
6. Navigation and routing
7. Theme switching implementation
8. Build and deployment approach

**Deferred Decisions (Post-MVP):**
- Live code editor integration
- CI pipeline for example validation
- Community contribution workflow

### Technology Stack

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| Runtime | .NET | 9.0 | Latest LTS, required for current Blazor features |
| UI Framework | Blazor | .NET 9 | First-class support for MudBlazor components |
| Component Library | MudBlazor | 8.x (latest stable) | Target library for the guide |
| Styling | CSS + MudBlazor Theme | — | Native CSS for overrides, MudBlazor theme for integration |
| Hosting | Static Web Apps or GitHub Pages | — | WASM published as static site |

### Content Architecture

**Decision: Organize by Chart Type with Cross-Cutting Sections**

Each chart type gets its own Razor page with consistent subsections. Cross-cutting topics (theme integration, responsive sizing, ChartOptions reference) get dedicated pages.

**Rationale:** Matches how developers search for information — "how do I customize a bar chart?" not "how do I use ChartPalette across chart types?"

### Example Isolation Pattern

**Decision: Each example is a self-contained Razor component**

Every code example is implemented as an independent Blazor component that:
- Has its own `@code` block with all required data
- Uses component-scoped CSS (`::deep` where needed)
- Can be rendered independently on the page
- Includes inline comments explaining the customization

**Rationale:** Matches FR37-FR40 requirements for copy-paste-ready, self-contained examples. A developer can grab any single component and drop it into their project.

### CSS Strategy

**Decision: Three-tier CSS approach**

1. **MudBlazor Theme Variables** — for global color/palette customization (demonstrated in Theme Integration section)
2. **Component-Scoped CSS** — for per-example styling using `::deep` to target MudBlazor's rendered SVG
3. **Global CSS Overrides** — for cross-chart patterns documented in the cross-cutting section

**Rationale:** Demonstrates all three approaches developers will use in real projects, from simplest (theme variables) to most granular (component-scoped SVG targeting).

### Navigation & Routing

**Decision: Sidebar navigation with chart type grouping**

- Top-level: Getting Started, Chart Types (expandable), Cross-Cutting Topics
- Chart Types: Bar, Line, Pie, Donut, HeatMap, Sankey, Stacked Bar, Time Series
- Cross-Cutting: Theme Integration, Responsive Sizing, ChartOptions Reference, CSS Class Reference

Route pattern: `/charts/{chart-type}` (e.g., `/charts/bar`, `/charts/line`)

### Theme Switching

**Decision: Built-in dark/light toggle using MudBlazor's `MudThemeProvider`**

The guide itself demonstrates theme switching, and all chart examples react to the active theme. This serves double duty — the toggle is both a feature of the guide and a documented pattern.

---

## Implementation Patterns & Consistency Rules

### Naming Patterns

**File Naming:**
- Pages: `PascalCase.razor` (e.g., `BarChart.razor`, `ThemeIntegration.razor`)
- Example components: `{ChartType}{Feature}Example.razor` (e.g., `BarColorExample.razor`, `LineInterpolationExample.razor`)
- CSS files: `{ComponentName}.razor.css` (Blazor convention)

**Code Naming:**
- C# properties/variables: `camelCase` for locals, `PascalCase` for properties
- CSS classes (custom): `chart-example-{descriptor}` (e.g., `chart-example-branded`, `chart-example-dark`)
- Route parameters: `kebab-case` in URLs

**Example Component Naming Convention:**
```
{ChartType}{CustomizationCategory}Example.razor
```
Examples:
- `BarColorPaletteExample.razor`
- `LineAreaGradientExample.razor`
- `DonutCenterTextExample.razor`
- `HeatMapCustomCellExample.razor`

### Structure Patterns

**Page Structure:** Every chart type page follows this exact structure:
1. Overview section with `<MudText>` description
2. Basic Setup example component
3. Property Reference section with `<MudSimpleTable>`
4. Customization examples (Color, Text, CSS, Advanced) as individual components
5. Complete Examples section

**Example Component Structure:** Every example component follows:
```razor
@* Brief description of what this example demonstrates *@
<MudPaper Class="pa-4 ma-2">
    <MudText Typo="Typo.h6">Example Title</MudText>
    <MudText Typo="Typo.body2" Class="mb-4">Description of customization.</MudText>

    @* Chart component with customizations *@

</MudPaper>

@code {
    // All data and configuration self-contained here
}
```

**CSS Override Pattern:** Every CSS example follows:
```css
/* Target: {description of what we're styling} */
/* MudBlazor class: {original class name} */
::deep .mud-chart-serie {
    /* override rules here */
}
```

### Format Patterns

**Property Reference Tables:** Consistent format across all chart types:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `PropertyName` | `Type` | `default` | What it controls |

**Code Example Blocks:** Always include:
1. The Razor markup
2. The `@code` block
3. Any required CSS (in a separate code block labeled CSS)
4. Comments explaining non-obvious choices

### Process Patterns

**Example Validation:**
- Every example must compile with `dotnet build`
- Every example must render without JavaScript errors
- Property tables must match MudBlazor's actual API

**Version Tracking:**
- Top of each page: `@* Verified against MudBlazor {version} *@`
- When updating: change the version comment, re-validate examples

---

## Project Structure & Boundaries

### Complete Project Directory Structure

```
MudBlazor.Charts/
├── MudBlazor.Charts.sln
├── README.md
├── .gitignore
├── .editorconfig
│
├── src/
│   └── MudBlazor.Charts/
│       ├── MudBlazor.Charts.csproj
│       ├── Program.cs
│       ├── _Imports.razor
│       ├── App.razor
│       ├── Routes.razor
│       │
│       ├── Components/
│       │   ├── Layout/
│       │   │   ├── MainLayout.razor
│       │   │   ├── MainLayout.razor.css
│       │   │   ├── NavMenu.razor
│       │   │   └── NavMenu.razor.css
│       │   │
│       │   └── Pages/
│       │       ├── Home.razor
│       │       │
│       │       ├── Charts/
│       │       │   ├── BarChart.razor
│       │       │   ├── LineChart.razor
│       │       │   ├── PieChart.razor
│       │       │   ├── DonutChart.razor
│       │       │   ├── HeatMapChart.razor
│       │       │   ├── SankeyChart.razor
│       │       │   ├── StackedBarChart.razor
│       │       │   └── TimeSeriesChart.razor
│       │       │
│       │       └── CrossCutting/
│       │           ├── ThemeIntegration.razor
│       │           ├── ResponsiveSizing.razor
│       │           ├── ChartOptionsReference.razor
│       │           └── CssClassReference.razor
│       │
│       ├── Examples/
│       │   ├── Bar/
│       │   │   ├── BarBasicExample.razor
│       │   │   ├── BarColorPaletteExample.razor
│       │   │   ├── BarLabelRotationExample.razor
│       │   │   ├── BarCustomGraphicsExample.razor
│       │   │   ├── BarCssOverrideExample.razor
│       │   │   └── BarResponsiveExample.razor
│       │   │
│       │   ├── Line/
│       │   │   ├── LineBasicExample.razor
│       │   │   ├── LineInterpolationExample.razor
│       │   │   ├── LineAreaFillExample.razor
│       │   │   ├── LineDataMarkersExample.razor
│       │   │   ├── LineHideSeriesExample.razor
│       │   │   └── LineCssGradientExample.razor
│       │   │
│       │   ├── Pie/
│       │   │   ├── PieBasicExample.razor
│       │   │   ├── PieColorExample.razor
│       │   │   ├── PieLegendExample.razor
│       │   │   └── PieCssOverrideExample.razor
│       │   │
│       │   ├── Donut/
│       │   │   ├── DonutBasicExample.razor
│       │   │   ├── DonutCenterTextExample.razor
│       │   │   ├── DonutCenterIconExample.razor
│       │   │   ├── DonutLegendPositionExample.razor
│       │   │   └── DonutDynamicDataExample.razor
│       │   │
│       │   ├── HeatMap/
│       │   │   ├── HeatMapBasicExample.razor
│       │   │   ├── HeatMapGradientExample.razor
│       │   │   ├── HeatMapCustomCellExample.razor
│       │   │   ├── HeatMapSmoothGradientExample.razor
│       │   │   └── HeatMapScaleExample.razor
│       │   │
│       │   ├── Sankey/
│       │   │   ├── SankeyBasicExample.razor
│       │   │   ├── SankeyNodeStyleExample.razor
│       │   │   ├── SankeyEdgeOpacityExample.razor
│       │   │   ├── SankeyHighlightExample.razor
│       │   │   └── SankeyLabelExample.razor
│       │   │
│       │   ├── StackedBar/
│       │   │   ├── StackedBarBasicExample.razor
│       │   │   ├── StackedBarWidthExample.razor
│       │   │   ├── StackedBarColorExample.razor
│       │   │   └── StackedBarAnnotationExample.razor
│       │   │
│       │   ├── TimeSeries/
│       │   │   ├── TimeSeriesBasicExample.razor
│       │   │   ├── TimeSeriesAreaExample.razor
│       │   │   ├── TimeSeriesMarkersExample.razor
│       │   │   ├── TimeSeriesFormatExample.razor
│       │   │   └── TimeSeriesGridLinesExample.razor
│       │   │
│       │   └── CrossCutting/
│       │       ├── ThemeSwitchExample.razor
│       │       ├── BrandPaletteExample.razor
│       │       ├── ResponsiveGridExample.razor
│       │       ├── DarkModeExample.razor
│       │       └── GlobalCssOverrideExample.razor
│       │
│       └── wwwroot/
│           ├── css/
│           │   └── app.css
│           └── favicon.ico
│
├── docs/
│   └── (generated guide content / markdown exports)
│
└── _bmad-output/
    └── planning-artifacts/
        ├── prd.md
        └── architecture.md
```

### Architectural Boundaries

**Page ↔ Example Boundary:**
Pages (`Charts/*.razor`) reference Example components but never contain chart logic directly. Pages are layout containers; Examples are self-contained demos.

**Example ↔ MudBlazor Boundary:**
Examples use only public MudBlazor APIs. No reflection, no internal class access, no private field manipulation. If MudBlazor doesn't expose it publicly, we document it as a limitation.

**CSS ↔ SVG Boundary:**
CSS overrides target MudBlazor's rendered SVG elements. The guide explicitly documents which CSS classes are stable vs. which might change between MudBlazor versions.

### Requirements to Structure Mapping

| FR Category | Directory | Key Files |
|-------------|-----------|-----------|
| FR1-FR4: Content Structure | `Components/Pages/Charts/` | All chart type pages |
| FR5-FR8: Color Customization | `Examples/{Type}/` | `*ColorPaletteExample.razor`, `*ColorExample.razor` |
| FR9-FR13: Text & Labels | `Examples/{Type}/` | `*LabelExample.razor`, `*FormatExample.razor` |
| FR14-FR18: CSS Styling | `Examples/{Type}/` | `*CssOverrideExample.razor` |
| FR19-FR22: SVG & Custom Graphics | `Examples/{Type}/` | `*CustomGraphicsExample.razor`, `*CenterTextExample.razor` |
| FR23-FR30: Chart Configuration | `Examples/{Type}/` | Type-specific config examples |
| FR31-FR33: Responsive & Layout | `Examples/CrossCutting/` | `ResponsiveGridExample.razor` |
| FR34-FR36: Theme Integration | `Examples/CrossCutting/` | `ThemeSwitchExample.razor`, `BrandPaletteExample.razor` |
| FR37-FR40: Code Examples | All `Examples/` | Every example component |

### Data Flow

```
User navigates to chart type page
  → Page renders NavMenu + content sections
    → Each section embeds Example components
      → Example component renders MudBlazor chart with customizations
        → Chart renders SVG in browser
          → Component-scoped CSS applies overrides to SVG
```

---

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
All technology choices (.NET 9, Blazor, MudBlazor 8.x) are fully compatible. MudBlazor is designed for Blazor, and the Interactive Auto rendering mode supports both Server and WASM — covering the NFR requirement for dual hosting model validation.

**Pattern Consistency:**
Naming conventions (PascalCase files, `{ChartType}{Feature}Example` pattern) align with Blazor conventions. CSS isolation via `::deep` is the standard Blazor pattern for component libraries.

**Structure Alignment:**
The project structure separates Pages (layout) from Examples (self-contained demos), enabling FR2 (all customization in one section) and FR37 (every example includes full code).

### Requirements Coverage Validation ✅

**Functional Requirements Coverage:**
All 40 FRs map to specific directories and example components. Every FR category has corresponding files in the project structure.

**Non-Functional Requirements Coverage:**
- Accuracy: Each example compiles as part of the Blazor project (`dotnet build` validates)
- Maintainability: Chart types are isolated directories; updating one doesn't affect others
- Usability: Self-contained example pattern ensures copy-paste readiness
- Accessibility: Cross-cutting section includes contrast ratio and ARIA examples

### Implementation Readiness Validation ✅

**Decision Completeness:** All critical and important decisions documented with specific technology versions.

**Structure Completeness:** Full directory tree with 50+ specific files mapped to requirements.

**Pattern Completeness:** Naming, structure, format, and process patterns defined with examples.

### Architecture Completeness Checklist

**✅ Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed (medium — documentation project)
- [x] Technical constraints identified (MudBlazor 8.x, .NET 9, SVG rendering)
- [x] Cross-cutting concerns mapped (theming, versioning, CSS isolation)

**✅ Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Content architecture defined (by chart type)
- [x] Example isolation pattern established

**✅ Implementation Patterns**
- [x] Naming conventions established
- [x] Structure patterns defined (page/example separation)
- [x] Example component template defined
- [x] CSS override pattern documented

**✅ Project Structure**
- [x] Complete directory structure with all files
- [x] Component boundaries established (Page ↔ Example ↔ MudBlazor)
- [x] Requirements to structure mapping complete
- [x] Data flow documented

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High

**Key Strengths:**
- Clean separation between documentation pages and self-contained examples
- Consistent patterns across all 8 chart types
- Direct traceability from every FR to specific files
- Standard Blazor project — no exotic dependencies or patterns

**Areas for Future Enhancement:**
- Live code editor integration (Phase 2)
- Automated example validation in CI (Phase 3)
- Search functionality for finding specific customization patterns
- Community contribution guidelines and PR templates

### Implementation Handoff

**AI Agent Guidelines:**
- Follow the `{ChartType}{Feature}Example.razor` naming pattern exactly
- Every example component must be self-contained with its own `@code` block
- Use `::deep` for all CSS overrides targeting MudBlazor chart elements
- Include inline comments explaining customization choices
- Follow the example component structure template defined in Patterns section

**First Implementation Priority:**
```bash
dotnet new blazor -n MudBlazor.Charts -f net9.0 --interactivity Auto
cd MudBlazor.Charts
dotnet add package MudBlazor
```
Then set up `MainLayout.razor` with MudBlazor providers and the NavMenu structure.
