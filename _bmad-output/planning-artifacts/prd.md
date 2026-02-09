---
stepsCompleted: [step-01-init, step-02-discovery, step-03-success, step-04-journeys, step-05-domain, step-06-innovation, step-07-project-type, step-08-scoping, step-09-functional, step-10-nonfunctional, step-11-polish, step-12-complete]
inputDocuments: [product-brief-MudBlazor.Charts-2026-02-09.md]
date: 2026-02-09
author: Itsichlis001
workflowType: prd
classification:
  projectType: documentation_guide
  domain: developer_tools
  complexity: medium
  projectContext: greenfield
---

# Product Requirements Document - MudBlazor.Charts

**Author:** Itsichlis001
**Date:** 2026-02-09

## Executive Summary

MudBlazor.Charts is a comprehensive, example-driven guide for developers who need to go beyond the basics when working with MudBlazor's chart components. While MudBlazor's official documentation covers API surfaces, it leaves developers hunting through GitHub issues, forums, and trial-and-error when they need to customize colors, apply CSS overrides, style labels, build branded dashboards, or combine SVG graphics with chart data.

This guide fills that gap: a single, authoritative resource covering all 8 chart types (Bar, Line, Pie, Donut, HeatMap, Sankey, Stacked Bar, Time Series) with production-ready code examples, advanced CSS customization techniques, custom theming strategies, and real-world patterns for the latest MudBlazor versions.

**Key Differentiator:** Unlike scattered blog posts or basic API docs, this guide treats chart customization as a first-class concern — showing developers not just *what* properties exist, but *how* to combine them with CSS, SVG, and MudBlazor's theming system to produce polished, branded visualizations.

---

## Core Vision

### Problem Statement

Blazor developers using MudBlazor charts frequently hit a wall when they need to go beyond default styling. The official docs show basic usage and list API properties, but don't demonstrate how to:

- Override chart colors to match a brand palette
- Customize axis labels, fonts, and text formatting
- Apply CSS to specific chart elements (bars, lines, pie segments, legends)
- Use `<CustomGraphics>` for SVG overlays and annotations
- Build responsive, themed charts that adapt to dark/light modes
- Combine multiple chart options for complex visualizations
- Style tooltips, legends, and data markers

### Problem Impact

- Developers waste hours experimenting with CSS selectors and chart properties
- Teams ship charts with default MudBlazor styling that doesn't match their application's brand
- Inconsistent chart styling across projects due to lack of documented patterns
- Junior developers avoid chart customization entirely, settling for "good enough" defaults
- Community forums are flooded with repeated questions about the same customization patterns

### Why Existing Solutions Fall Short

- **Official MudBlazor Docs:** Cover API properties but lack advanced customization examples and CSS guidance
- **Blog Posts:** Scattered, often outdated, and rarely cover more than one chart type
- **Stack Overflow / GitHub Issues:** Fragmented solutions without context or full working examples
- **YouTube Tutorials:** Typically cover basic setup, not deep customization
- **No single resource** combines all chart types with advanced styling in one place

### Proposed Solution

A structured, example-heavy guide organized by chart type and customization concern. Each section provides:

1. **Complete, copy-paste-ready code examples** in Blazor/C# with inline CSS
2. **CSS class reference** for every styleable chart element
3. **Before/after visual patterns** showing default vs. customized output
4. **Theme integration patterns** showing how to leverage MudBlazor's theming system
5. **Advanced techniques** including SVG overlays, custom palettes, responsive sizing, and animation control
6. **Cross-chart patterns** that apply to multiple chart types

### Key Differentiators

- **All 8 chart types covered** — Bar, Line, Pie, Donut, HeatMap, Sankey, Stacked Bar, Time Series
- **Latest MudBlazor version** — aligned with current API including newer charts (HeatMap, Sankey, Time Series)
- **Progressive complexity** — each chart section goes from basic customization to advanced CSS/SVG techniques
- **Production patterns** — real-world examples like branded dashboards, dark mode charts, and responsive layouts
- **CSS-first approach** — teaches developers to think in CSS classes and style overrides, not just C# properties

---

## Success Criteria

### User Success

- A developer can find any chart customization pattern within 2 minutes of searching the guide
- Code examples compile and render correctly when copy-pasted into a MudBlazor 8.x project
- Developers move from "default styling" to "branded charts" within a single reading session
- The guide answers 90%+ of common MudBlazor chart styling questions without needing external sources

### Business Success

- Becomes a go-to community resource for MudBlazor chart customization
- Reduces repeated questions in MudBlazor GitHub issues and forums
- Drives traffic and establishes authority in the Blazor/MudBlazor ecosystem

### Technical Success

- All code examples validated against the latest stable MudBlazor NuGet package
- CSS selectors verified against actual rendered SVG/HTML output
- Examples cover both Blazor Server and Blazor WebAssembly hosting models
- Guide structure supports incremental updates as MudBlazor releases new versions

### Measurable Outcomes

- Every chart type has minimum 5 customization examples (basic to advanced)
- Every CSS class used in charts is documented with usage examples
- Cross-browser compatibility notes included for CSS techniques
- All examples include both the C# code and the CSS required

---

## Product Scope

### MVP - Minimum Viable Product

**Core content covering all 8 chart types with essential customization:**

1. **Per-chart-type sections:** Bar, Line, Pie, Donut, HeatMap, Sankey, Stacked Bar, Time Series
2. **For each chart type:**
   - Property reference with descriptions and defaults
   - Color customization (ChartPalette, CSS variables, inline styles)
   - Label and text customization (axis labels, legends, tooltips, data markers)
   - Basic CSS override examples targeting `.mud-chart-serie` and related classes
   - At least one advanced example using `<CustomGraphics>` or SVG overlay
3. **Cross-cutting sections:**
   - MudBlazor theme integration for charts
   - Dark mode / light mode chart patterns
   - Responsive chart sizing
   - ChartOptions reference (shared options across chart types)

### Growth Features (Post-MVP)

- Interactive code playground / live demo integration
- Dashboard composition patterns (multiple charts in layouts)
- Animation and transition customization
- Accessibility patterns for charts (ARIA labels, screen reader support)
- Performance optimization for large datasets
- Chart event handling patterns (click, hover, selection callbacks)

### Vision (Future)

- Companion NuGet package with pre-built chart themes
- Community-contributed chart style gallery
- Integration with MudBlazor's design token system
- Video walkthroughs for complex customization scenarios
- Automated example validation CI pipeline

---

## User Journeys

### Journey 1: Marco — The Brand-Conscious Developer

**Situation:** Marco is a mid-level Blazor developer building an internal dashboard for his company. The dashboard uses MudBlazor and needs bar and line charts that match the company's brand colors (specific hex values), not MudBlazor's defaults.

**Opening Scene:** Marco adds a `<MudChart>` and it renders with MudBlazor's purple/blue palette. His designer says "make it match our brand." Marco checks the docs, finds `ChartPalette` but isn't sure how to apply it across all charts consistently.

**Rising Action:** Marco opens the guide, navigates to "Color Customization" in the Bar Chart section. He finds a complete example showing `ChartOptions.ChartPalette` with custom hex values, plus a CSS variable approach for theme-wide consistency.

**Climax:** He discovers the cross-cutting "Theme Integration" section that shows how to override MudBlazor's CSS variables globally so ALL charts pick up brand colors automatically — no per-chart configuration needed.

**Resolution:** Marco's dashboard charts now match the brand perfectly. He bookmarks the guide for his team.

### Journey 2: Ayesha — The CSS Power User

**Situation:** Ayesha is a senior developer who knows CSS deeply but is new to MudBlazor charts. She needs to style specific elements — rounded bar corners, gradient fills on line areas, custom legend positioning with flexbox, and styled tooltips.

**Opening Scene:** Ayesha inspects the rendered chart SVG in browser devtools and sees MudBlazor CSS classes, but doesn't know which ones are safe to override vs. which will break functionality.

**Rising Action:** She finds the guide's CSS class reference for each chart type. The guide documents `.mud-chart-serie`, hover filters, and SVG element structure with explicit "safe to override" guidance.

**Climax:** Using the advanced CSS section, Ayesha applies custom CSS with `::deep` selectors in her Blazor component, achieving gradient fills and rounded rectangles on bar charts using SVG CSS properties.

**Resolution:** Ayesha builds a visually distinctive chart component library for her team, all based on patterns from the guide.

### Journey 3: Dev — The Copy-Paste Pragmatist

**Situation:** Dev is a junior developer who just needs a pie chart with custom colors and a center label showing a total value. He doesn't want to understand the entire API — he just wants working code.

**Opening Scene:** Dev searches "MudBlazor donut chart center text" and lands on the guide.

**Rising Action:** He finds the Donut Chart section with a complete, copy-paste example using `<CustomGraphics>` to render centered text inside the donut hole.

**Climax:** The example works on first paste. Dev sees adjacent examples for color customization and applies those too.

**Resolution:** Dev has a styled donut chart in 10 minutes. He starts exploring other chart types in the guide for his next task.

### Journey 4: Sarah — The Technical Lead Maintaining the Guide

**Situation:** Sarah maintains the guide and needs to update it when MudBlazor releases new chart features or API changes.

**Opening Scene:** MudBlazor releases a new version with additional `ChartOptions` properties.

**Rising Action:** She checks the guide's structure — each chart type is a self-contained section. She identifies which sections need updates by comparing the API changelog against the documented properties.

**Climax:** She adds new examples for the new properties, validates them against the latest NuGet package, and updates the version compatibility note.

**Resolution:** The guide stays current with minimal effort due to its modular structure.

### Journey Requirements Summary

| Journey | Key Capabilities Required |
|---------|--------------------------|
| Marco (Brand) | Color customization, theme integration, ChartPalette reference |
| Ayesha (CSS) | CSS class reference, SVG structure docs, ::deep selector patterns |
| Dev (Pragmatist) | Copy-paste examples, CustomGraphics, per-chart-type sections |
| Sarah (Maintainer) | Modular structure, version compatibility, property reference tables |

---

## Documentation Guide Specific Requirements

### Content Architecture

Each chart type section follows a consistent structure:

1. **Overview** — What the chart does, when to use it
2. **Basic Setup** — Minimal working example
3. **Property Reference** — Table of all parameters with types, defaults, and descriptions
4. **Color Customization** — ChartPalette, CSS variables, inline styles, theme integration
5. **Text & Label Customization** — Axis labels, legends, tooltips, data markers, formatting strings
6. **CSS Overrides** — Safe CSS classes, `::deep` patterns, SVG styling
7. **Advanced Techniques** — CustomGraphics/SVG overlays, responsive sizing, animation
8. **Complete Examples** — 3-5 production-ready code blocks with rendered output descriptions

### Chart-Specific Coverage

**Bar Chart:**
- `ChartSeries`, `XAxisLabels`, `AxisChartOptions`
- `MatchBoundsToSize`, `XAxisLabelRotation`
- `<CustomGraphics>` SVG overlay patterns
- CSS targeting for individual bars and axis elements

**Line Chart:**
- `LineStrokeWidth`, `InterpolationOption` (Straight, NaturalSpline, EndSlope, Periodic)
- `LineDisplayType` (Line vs Area)
- `ShowDataMarkers`, `CanHideSeries`
- `YAxisTicks`, `YAxisFormat` (e.g., currency "c2")
- Area fill gradient CSS techniques

**Pie Chart:**
- `InputData`, `InputLabels`
- Segment color customization
- Legend positioning and styling
- Selection highlighting

**Donut Chart:**
- All Pie Chart properties plus center hole styling
- `<CustomGraphics>` center text/icon patterns
- `LegendPosition` (Top, Bottom, Left, Right, Start, End)
- Dynamic data operations (add, remove, randomize)

**HeatMap Chart:**
- `ChartPalette` gradient interpolation (1-5 colors)
- `MudHeatMapCell` individual cell customization
- `EnableSmoothGradient`, `ShowLabels`, `ShowToolTips`
- `ValueFormatString`, `XAxisLabelPosition`, `YAxisLabelPosition`
- Custom cell content (icons, SVG, images via `ChildContent`)
- `MinValue`/`MaxValue` scale normalization

**Sankey Chart:**
- `SankeyChartNode` and `SankeyChartEdge` data models
- `NodeChartOptions`: `NodeWidth`, `EdgeOpacity`, `LabelFontSize`, `LabelPadding`
- `ShowEdgeLabels`, `ShowNodeValues`, `HighlightOnHover`, `HighlightColor`
- `HideNodesSmallerThan`, `HideNodesWithNoEdges`, `OrderNodesByValue`

**Stacked Bar Chart:**
- `StackedBarWidthRatio` (0.1–1.0)
- `AxisChartOptions` shared with Bar Chart
- `<CustomGraphics>` for annotations
- Segment color assignment per series

**Time Series Chart:**
- `TimeSeriesChartSeries` with `TimeValue` data points (DateTime + value)
- `TimeLabelSpacing` (TimeSpan), `TimeLabelSpacingRounding`
- `DataMarkerTooltipTimeLabelFormat`, `DataMarkerTooltipTitleFormat`
- `LineDisplayType` (Line vs Area per series)
- `YAxisLines`, `XAxisLines`, `YAxisRequireZeroPoint`, `MaxNumYAxisTicks`

### Implementation Considerations

- All examples target **MudBlazor 8.x** (latest stable)
- Code examples use **.NET 9** Blazor syntax
- CSS examples use component-scoped styles with `::deep` where needed
- SVG examples leverage MudBlazor's built-in SVG rendering pipeline
- Examples validated in both Blazor Server and WebAssembly

---

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Content-first documentation — ship the core chart customization guide covering all 8 chart types with essential property references, color customization, and CSS patterns. Validate that developers find it useful before expanding to advanced topics.

### MVP Feature Set (Phase 1)

**Core Content:**
- All 8 chart type sections with consistent structure
- Property reference tables for each chart type
- Color customization examples (ChartPalette, CSS variables)
- Label/text customization examples
- Basic CSS override patterns
- Theme integration section (dark/light mode)
- Responsive sizing patterns
- At least 3 complete examples per chart type

**Must-Have Capabilities:**
- Working code examples for latest MudBlazor version
- CSS class reference for chart elements
- `<CustomGraphics>` / SVG examples for applicable charts
- Cross-chart `ChartOptions` reference

### Post-MVP Features

**Phase 2 (Growth):**
- Interactive live demos (Blazor WASM playground)
- Dashboard composition patterns
- Chart event handling deep dive
- Performance optimization for large datasets
- Animation and transition customization

**Phase 3 (Expansion):**
- Companion NuGet theme package
- Community style gallery
- Video walkthroughs
- Automated CI validation of examples
- Accessibility patterns (ARIA, screen reader)

### Risk Mitigation Strategy

**Technical Risks:** MudBlazor API changes between versions — mitigated by documenting target version prominently and structuring content modularly for easy updates.

**Market Risks:** Developers may not discover the guide — mitigated by publishing in formats that rank well (GitHub, blog cross-posts, MudBlazor community channels).

**Resource Risks:** Guide becomes outdated — mitigated by modular section structure allowing incremental updates per chart type.

---

## Functional Requirements

### Content Structure & Navigation

- FR1: Reader can navigate to any chart type section directly from a table of contents
- FR2: Reader can find all customization options for a specific chart type in one section
- FR3: Each chart type section follows an identical structure for consistency
- FR4: Reader can distinguish between MudBlazor C# properties and CSS customization approaches

### Color Customization

- FR5: Reader can apply custom color palettes to any chart type using `ChartOptions.ChartPalette`
- FR6: Reader can override chart colors using CSS variables tied to MudBlazor's theme
- FR7: Reader can apply per-series or per-segment colors using inline styles
- FR8: Reader can implement dark mode / light mode color switching for charts

### Text & Label Customization

- FR9: Reader can customize X-axis and Y-axis label text, rotation, and positioning
- FR10: Reader can format numeric labels using format strings (currency, percentage, decimal)
- FR11: Reader can customize legend text, position, and visibility
- FR12: Reader can add and style tooltip content and data marker labels
- FR13: Reader can control label font size and styling via CSS

### CSS Styling

- FR14: Reader can identify which CSS classes apply to each chart element
- FR15: Reader can apply `::deep` CSS overrides in component-scoped styles
- FR16: Reader can style SVG elements (bars, lines, paths, circles) rendered by charts
- FR17: Reader can customize hover effects and interactive states
- FR18: Reader can apply gradients, borders, and shadows to chart elements

### SVG & Custom Graphics

- FR19: Reader can add text overlays to charts using `<CustomGraphics>`
- FR20: Reader can render icons or images inside donut chart centers
- FR21: Reader can add SVG annotations (lines, shapes, labels) to any axis chart
- FR22: Reader can style custom SVG content with inline or external CSS

### Chart Configuration

- FR23: Reader can configure interpolation modes for line charts (Straight, NaturalSpline, EndSlope, Periodic)
- FR24: Reader can configure line stroke width, data markers, and area fills
- FR25: Reader can configure heat map gradient interpolation with 1-5 color palettes
- FR26: Reader can customize individual heat map cells with custom content
- FR27: Reader can configure Sankey node width, edge opacity, label sizing, and hover highlighting
- FR28: Reader can configure time series time label spacing, rounding, and tooltip formats
- FR29: Reader can configure stacked bar width ratios and axis options
- FR30: Reader can toggle series visibility using `CanHideSeries`

### Responsive & Layout

- FR31: Reader can implement responsive chart sizing using percentage widths
- FR32: Reader can embed charts in MudBlazor grid layouts (`MudGrid`, `MudItem`)
- FR33: Reader can wrap charts in `MudPaper` and `MudCard` with proper spacing

### Theme Integration

- FR34: Reader can connect chart colors to MudBlazor theme palette (Primary, Secondary, Tertiary)
- FR35: Reader can create reusable chart theme configurations
- FR36: Reader can switch chart appearance when the application theme changes

### Code Examples

- FR37: Every code example includes both the Razor markup and `@code` block
- FR38: Every CSS example includes the complete CSS rule with proper selector
- FR39: Examples include comments explaining non-obvious customization choices
- FR40: Examples specify which MudBlazor version they target

---

## Non-Functional Requirements

### Accessibility

- All code examples use semantic HTML comments for screen reader context
- Color customization examples include guidance on contrast ratios for chart readability
- Examples demonstrate ARIA label patterns where applicable

### Maintainability

- Each chart type section is self-contained and can be updated independently
- Property reference tables can be diff-checked against MudBlazor release notes
- Code examples are structured for automated build validation
- Version compatibility is explicitly stated at the top of the document

### Accuracy

- All C# code examples compile against the documented MudBlazor NuGet version
- All CSS selectors match the actual rendered output of MudBlazor chart components
- Property types, defaults, and descriptions match the official MudBlazor API
- Examples are tested in both Blazor Server and Blazor WebAssembly

### Usability

- Code examples are copy-paste ready — no missing imports or dependencies
- Each example is self-contained (does not require reading other examples first)
- Progressive complexity within each section (basic → intermediate → advanced)
- Clear labeling distinguishes "C# property approach" from "CSS override approach"
