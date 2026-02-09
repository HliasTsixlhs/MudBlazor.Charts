---
stepsCompleted: [step-01-validate-prerequisites, step-02-design-epics, step-03-create-stories, step-04-final-validation]
inputDocuments: [prd.md, architecture.md]
status: complete
completedAt: 2026-02-09
---

# MudBlazor.Charts - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for MudBlazor.Charts, decomposing the 40 functional requirements from the PRD and the architectural decisions into implementable stories organized by user value.

## Requirements Inventory

### Functional Requirements

- FR1: Reader can navigate to any chart type section directly from a table of contents
- FR2: Reader can find all customization options for a specific chart type in one section
- FR3: Each chart type section follows an identical structure for consistency
- FR4: Reader can distinguish between MudBlazor C# properties and CSS customization approaches
- FR5: Reader can apply custom color palettes to any chart type using `ChartOptions.ChartPalette`
- FR6: Reader can override chart colors using CSS variables tied to MudBlazor's theme
- FR7: Reader can apply per-series or per-segment colors using inline styles
- FR8: Reader can implement dark mode / light mode color switching for charts
- FR9: Reader can customize X-axis and Y-axis label text, rotation, and positioning
- FR10: Reader can format numeric labels using format strings (currency, percentage, decimal)
- FR11: Reader can customize legend text, position, and visibility
- FR12: Reader can add and style tooltip content and data marker labels
- FR13: Reader can control label font size and styling via CSS
- FR14: Reader can identify which CSS classes apply to each chart element
- FR15: Reader can apply `::deep` CSS overrides in component-scoped styles
- FR16: Reader can style SVG elements (bars, lines, paths, circles) rendered by charts
- FR17: Reader can customize hover effects and interactive states
- FR18: Reader can apply gradients, borders, and shadows to chart elements
- FR19: Reader can add text overlays to charts using `<CustomGraphics>`
- FR20: Reader can render icons or images inside donut chart centers
- FR21: Reader can add SVG annotations (lines, shapes, labels) to any axis chart
- FR22: Reader can style custom SVG content with inline or external CSS
- FR23: Reader can configure interpolation modes for line charts (Straight, NaturalSpline, EndSlope, Periodic)
- FR24: Reader can configure line stroke width, data markers, and area fills
- FR25: Reader can configure heat map gradient interpolation with 1-5 color palettes
- FR26: Reader can customize individual heat map cells with custom content
- FR27: Reader can configure Sankey node width, edge opacity, label sizing, and hover highlighting
- FR28: Reader can configure time series time label spacing, rounding, and tooltip formats
- FR29: Reader can configure stacked bar width ratios and axis options
- FR30: Reader can toggle series visibility using `CanHideSeries`
- FR31: Reader can implement responsive chart sizing using percentage widths
- FR32: Reader can embed charts in MudBlazor grid layouts (`MudGrid`, `MudItem`)
- FR33: Reader can wrap charts in `MudPaper` and `MudCard` with proper spacing
- FR34: Reader can connect chart colors to MudBlazor theme palette (Primary, Secondary, Tertiary)
- FR35: Reader can create reusable chart theme configurations
- FR36: Reader can switch chart appearance when the application theme changes
- FR37: Every code example includes both the Razor markup and `@code` block
- FR38: Every CSS example includes the complete CSS rule with proper selector
- FR39: Examples include comments explaining non-obvious customization choices
- FR40: Examples specify which MudBlazor version they target

### NonFunctional Requirements

- NFR-ACC: Color examples include contrast ratio guidance; ARIA label patterns demonstrated
- NFR-MAINT: Each chart type section independently updatable; version compatibility explicitly stated
- NFR-ACCU: All code compiles against MudBlazor 8.x; CSS selectors match actual rendered output
- NFR-USE: Examples are copy-paste ready, self-contained, progressively complex

### Additional Requirements

- Architecture specifies .NET 9 Blazor Web App with Interactive Auto rendering
- Initialization via `dotnet new blazor` + `dotnet add package MudBlazor`
- Example components follow `{ChartType}{Feature}Example.razor` naming pattern
- Pages separate from Examples (Pages = layout, Examples = self-contained demos)
- Three-tier CSS: theme variables → component-scoped `::deep` → global overrides
- Each example includes `@* Verified against MudBlazor {version} *@` comment

### FR Coverage Map

| FR | Epic | Coverage |
|----|------|----------|
| FR1 | Epic 1 | NavMenu with chart type routing |
| FR2 | Epic 1 | Per-chart-type page structure |
| FR3 | Epic 1 | Consistent page template |
| FR4 | Epic 2 | Labeling C# vs CSS approaches |
| FR5 | Epic 3 | ChartPalette example on Bar |
| FR6 | Epic 2 | CSS variable theme override examples |
| FR7 | Epic 3 | Per-series color on Bar |
| FR8 | Epic 2 | Dark/light mode switch example |
| FR9 | Epic 3 | Axis label customization on Bar |
| FR10 | Epic 3 | Format string example on Bar |
| FR11 | Epic 5 | Legend position on Pie/Donut |
| FR12 | Epic 4 | Data markers and tooltips on Line |
| FR13 | Epic 7 | Label font CSS on Time Series |
| FR14 | Epic 2 | CSS class reference page |
| FR15 | Epic 2 | ::deep pattern reference |
| FR16 | Epic 3 | SVG element styling on Bar |
| FR17 | Epic 3 | Hover effect customization |
| FR18 | Epic 3 | Gradient/shadow CSS on Bar |
| FR19 | Epic 3 | CustomGraphics overlay on Bar |
| FR20 | Epic 5 | Center text/icon on Donut |
| FR21 | Epic 3 | SVG annotations on Bar |
| FR22 | Epic 3 | SVG CSS styling |
| FR23 | Epic 4 | Interpolation modes on Line |
| FR24 | Epic 4 | Stroke width, markers, area fill on Line |
| FR25 | Epic 6 | HeatMap gradient palette |
| FR26 | Epic 6 | Custom cell content on HeatMap |
| FR27 | Epic 7 | Sankey node/edge customization |
| FR28 | Epic 7 | Time Series label spacing/format |
| FR29 | Epic 7 | Stacked Bar width ratio |
| FR30 | Epic 4 | CanHideSeries on Line |
| FR31 | Epic 2 | Responsive sizing examples |
| FR32 | Epic 2 | MudGrid layout examples |
| FR33 | Epic 2 | MudPaper/MudCard wrapping |
| FR34 | Epic 2 | Theme palette connection |
| FR35 | Epic 2 | Reusable theme config |
| FR36 | Epic 2 | Theme switch reactivity |
| FR37 | All | Every example has Razor + @code |
| FR38 | All | Every CSS example has full rule |
| FR39 | All | Comments on non-obvious choices |
| FR40 | All | Version target specified |

## Epic List

### Epic 1: Project Foundation & Navigation
Readers can navigate to any chart type and find a consistent, well-structured guide experience.
**FRs covered:** FR1, FR2, FR3

### Epic 2: Cross-Cutting Customization Patterns
Readers can understand theme integration, CSS override patterns, responsive sizing, and chart options that apply across all chart types.
**FRs covered:** FR4, FR6, FR8, FR14, FR15, FR31, FR32, FR33, FR34, FR35, FR36

### Epic 3: Bar Chart Customization Guide
Readers can fully customize Bar charts — colors, labels, CSS overrides, SVG overlays, hover effects, and advanced styling.
**FRs covered:** FR5, FR7, FR9, FR10, FR16, FR17, FR18, FR19, FR21, FR22

### Epic 4: Line Chart Customization Guide
Readers can customize Line charts — interpolation, stroke width, area fills, data markers, series visibility, and tooltips.
**FRs covered:** FR12, FR23, FR24, FR30

### Epic 5: Pie & Donut Chart Customization Guide
Readers can customize Pie and Donut charts — legends, center content, colors, and dynamic data.
**FRs covered:** FR11, FR20

### Epic 6: HeatMap Chart Customization Guide
Readers can customize HeatMap charts — gradient palettes, custom cells, labels, smooth gradients, and scale normalization.
**FRs covered:** FR25, FR26

### Epic 7: Sankey, Stacked Bar & Time Series Chart Guide
Readers can customize Sankey, Stacked Bar, and Time Series charts — node styling, bar width, time labels, and font CSS.
**FRs covered:** FR13, FR27, FR28, FR29

---

## Epic 1: Project Foundation & Navigation

Readers can navigate to any chart type section and find a consistent, well-structured guide with sidebar navigation and uniform page layout.

### Story 1.1: Initialize Blazor Project with MudBlazor

As a developer setting up the guide,
I want the project initialized with .NET 9 Blazor and MudBlazor 8.x,
So that all chart examples can be built on a working foundation.

**Acceptance Criteria:**

**Given** a fresh project directory
**When** the initialization commands are run (`dotnet new blazor`, `dotnet add package MudBlazor`)
**Then** the project compiles successfully with `dotnet build`
**And** MudBlazor services are registered in `Program.cs`
**And** `_Imports.razor` includes MudBlazor namespaces
**And** `App.razor` includes `<MudThemeProvider>`, `<MudPopoverProvider>`, and `<MudDialogProvider>`

### Story 1.2: Create Main Layout with Sidebar Navigation

As a reader,
I want a sidebar navigation menu that lists all chart types and cross-cutting sections,
So that I can quickly navigate to any topic.

**Acceptance Criteria:**

**Given** the Blazor project is set up with MudBlazor
**When** the reader opens the guide in a browser
**Then** a `MudNavMenu` sidebar displays with sections: "Getting Started", "Chart Types" (expandable: Bar, Line, Pie, Donut, HeatMap, Sankey, Stacked Bar, Time Series), "Cross-Cutting Topics"
**And** each nav item routes to the correct page (`/charts/bar`, `/charts/line`, etc.)
**And** the layout uses `MudLayout` with `MudAppBar` and `MudDrawer`

### Story 1.3: Create Chart Type Page Template

As a reader,
I want every chart type page to follow the same structure,
So that I always know where to find specific customization categories.

**Acceptance Criteria:**

**Given** the navigation structure exists
**When** the reader visits any chart type page
**Then** the page contains these sections in order: Overview, Basic Setup, Property Reference, Color Customization, Text & Label Customization, CSS Overrides, Advanced Techniques, Complete Examples
**And** each section uses consistent heading levels and spacing
**And** a `Home.razor` landing page exists with an introduction and links to all sections

---

## Epic 2: Cross-Cutting Customization Patterns

Readers can understand and apply theme integration, CSS override techniques, responsive sizing, and chart options that work across all MudBlazor chart types.

### Story 2.1: Theme Integration Guide Page

As a reader,
I want a dedicated page explaining how MudBlazor themes affect charts,
So that I can connect chart colors to my application's theme palette.

**Acceptance Criteria:**

**Given** the reader navigates to the Theme Integration page
**When** the page loads
**Then** it contains a `ThemeSwitchExample.razor` demonstrating dark/light toggle with `MudThemeProvider`
**And** a `BrandPaletteExample.razor` showing how to define custom `MudTheme` with `PaletteDark` and `PaletteLight` that charts pick up automatically
**And** text explains how MudBlazor CSS variables (`--mud-palette-primary`, etc.) map to chart colors
**And** all examples follow the `{ChartType}{Feature}Example.razor` naming pattern
**And** examples include `@* Verified against MudBlazor {version} *@` comment

### Story 2.2: CSS Class Reference Page

As a reader,
I want a reference page listing all CSS classes used by MudBlazor charts,
So that I know which classes are safe to override and how to target them.

**Acceptance Criteria:**

**Given** the reader navigates to the CSS Class Reference page
**When** the page loads
**Then** it lists `.mud-chart-serie`, `.mud-chart-serie-hovered`, SVG filter `url(#lighten)`, and other chart CSS classes
**And** each class includes: name, what it targets, which chart types use it, and whether it's safe to override
**And** a `GlobalCssOverrideExample.razor` demonstrates a `::deep` override pattern with before/after comparison
**And** text clearly distinguishes "C# property approach" from "CSS override approach" (FR4)

### Story 2.3: Responsive Sizing & Layout Guide Page

As a reader,
I want examples showing how to make charts responsive and embed them in MudBlazor layouts,
So that my charts adapt to different screen sizes.

**Acceptance Criteria:**

**Given** the reader navigates to the Responsive Sizing page
**When** the page loads
**Then** a `ResponsiveGridExample.razor` shows charts inside `MudGrid`/`MudItem` with percentage widths
**And** examples demonstrate `MudPaper` and `MudCard` wrapping with proper `Class="pa-4"` spacing
**And** a `DarkModeExample.razor` shows a chart that reacts to the app's theme toggle
**And** text explains `Width="100%"` vs fixed pixel sizing

### Story 2.4: ChartOptions Reference Page

As a reader,
I want a reference of all shared `ChartOptions` properties,
So that I understand options that apply across multiple chart types.

**Acceptance Criteria:**

**Given** the reader navigates to the ChartOptions Reference page
**When** the page loads
**Then** a property reference table lists all `ChartOptions` properties with type, default, and description
**And** a separate table lists `AxisChartOptions` properties
**And** text explains which chart types support which options
**And** examples show `ChartPalette` applied to multiple chart types in a single component

---

## Epic 3: Bar Chart Customization Guide

Readers can fully customize MudBlazor Bar charts — from basic color palettes to advanced CSS overrides, SVG overlays, and interactive styling.

### Story 3.1: Bar Chart Overview & Basic Setup

As a reader,
I want a Bar Chart page with an overview and minimal working example,
So that I understand the component's purpose and can get started quickly.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/bar`
**When** the page loads
**Then** it displays an overview explaining when to use bar charts
**And** a `BarBasicExample.razor` shows a minimal `<MudChart ChartType="ChartType.Bar">` with `ChartSeries` and `XAxisLabels`
**And** the example includes a complete `@code` block with sample data
**And** a property reference table lists all Bar chart parameters (ChartSeries, XAxisLabels, Width, Height, SelectedIndex, AxisChartOptions)

### Story 3.2: Bar Chart Color Customization

As a reader,
I want examples showing how to change bar colors using both C# properties and CSS,
So that I can match my brand palette.

**Acceptance Criteria:**

**Given** the reader is on the Bar Chart page, Color Customization section
**When** they view the examples
**Then** `BarColorPaletteExample.razor` demonstrates `ChartOptions.ChartPalette` with custom hex values
**And** a separate example shows per-series color assignment
**And** a CSS example shows overriding `.mud-chart-serie` fill colors with `::deep`
**And** comments explain each approach's trade-offs

### Story 3.3: Bar Chart Label & Axis Customization

As a reader,
I want examples showing how to customize bar chart axis labels and formatting,
So that I can control text display on my charts.

**Acceptance Criteria:**

**Given** the reader is on the Bar Chart page, Text & Label section
**When** they view the examples
**Then** `BarLabelRotationExample.razor` demonstrates `XAxisLabelRotation` (0-90 degrees) via `AxisChartOptions`
**And** an example shows `MatchBoundsToSize` behavior
**And** an example shows numeric formatting patterns
**And** all examples include `@code` blocks with `ChartOptions` configuration

### Story 3.4: Bar Chart CSS Overrides & SVG Styling

As a reader,
I want examples showing advanced CSS techniques for bar charts,
So that I can style SVG elements like bars, axes, and hover states.

**Acceptance Criteria:**

**Given** the reader is on the Bar Chart page, CSS Overrides section
**When** they view the examples
**Then** `BarCssOverrideExample.razor` demonstrates `::deep` targeting of SVG `<rect>` elements for bars
**And** an example customizes hover effects by overriding the `filter: url(#lighten)` behavior
**And** an example applies CSS gradients or shadows to bar elements
**And** each CSS example includes the complete CSS rule with proper selector (FR38)

### Story 3.5: Bar Chart Custom Graphics & Advanced Techniques

As a reader,
I want examples using `<CustomGraphics>` for SVG overlays on bar charts,
So that I can add annotations, labels, and decorative elements.

**Acceptance Criteria:**

**Given** the reader is on the Bar Chart page, Advanced Techniques section
**When** they view the examples
**Then** `BarCustomGraphicsExample.razor` demonstrates `<CustomGraphics>` with SVG text overlays
**And** an example shows adding SVG annotation lines and shapes
**And** `BarResponsiveExample.razor` demonstrates responsive bar chart sizing
**And** each SVG example shows both the SVG markup and any associated CSS styling

---

## Epic 4: Line Chart Customization Guide

Readers can customize MudBlazor Line charts — interpolation modes, stroke width, area fills, data markers, series visibility, and tooltips.

### Story 4.1: Line Chart Overview & Basic Setup

As a reader,
I want a Line Chart page with overview, basic example, and property reference,
So that I can get started with line chart customization.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/line`
**When** the page loads
**Then** `LineBasicExample.razor` shows a minimal line chart with multiple series
**And** the property reference table includes `LineStrokeWidth`, `InterpolationOption`, `LineDisplayType`, `ShowDataMarkers`, `CanHideSeries`, `YAxisTicks`, `YAxisFormat`

### Story 4.2: Line Interpolation & Display Types

As a reader,
I want examples of all interpolation modes and area vs line display,
So that I can choose the right visual style for my data.

**Acceptance Criteria:**

**Given** the reader is on the Line Chart page
**When** they view the interpolation section
**Then** `LineInterpolationExample.razor` shows all four modes (Straight, NaturalSpline, EndSlope, Periodic) side by side or toggleable
**And** `LineAreaFillExample.razor` demonstrates `LineDisplayType.Area` with filled regions
**And** examples show `LineStrokeWidth` range (1-10)

### Story 4.3: Line Data Markers, Series Visibility & Tooltips

As a reader,
I want examples showing data markers, series toggling, and tooltip customization,
So that I can create interactive, informative line charts.

**Acceptance Criteria:**

**Given** the reader is on the Line Chart page
**When** they view the interaction section
**Then** `LineDataMarkersExample.razor` demonstrates `ShowDataMarkers` with visible data points
**And** `LineHideSeriesExample.razor` shows `CanHideSeries="true"` with legend checkboxes
**And** an example shows `YAxisFormat` with currency format `"c2"`
**And** `LineCssGradientExample.razor` demonstrates CSS gradient fills on area charts using `::deep`

---

## Epic 5: Pie & Donut Chart Customization Guide

Readers can customize MudBlazor Pie and Donut charts — segment colors, legends, center content, and dynamic data operations.

### Story 5.1: Pie Chart Overview & Customization

As a reader,
I want a Pie Chart page with color and legend customization examples,
So that I can style pie charts for my application.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/pie`
**When** the page loads
**Then** `PieBasicExample.razor` shows a minimal pie chart with `InputData` and `InputLabels`
**And** `PieColorExample.razor` demonstrates custom segment colors
**And** `PieLegendExample.razor` shows `LegendPosition` options (Top, Bottom, Left, Right)
**And** `PieCssOverrideExample.razor` shows CSS hover effect customization
**And** property reference table lists `InputData`, `InputLabels`, `Width`, `Height`, `SelectedIndex`

### Story 5.2: Donut Chart Center Content & Dynamic Data

As a reader,
I want Donut chart examples with center text/icons and dynamic data operations,
So that I can create rich donut visualizations.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/donut`
**When** the page loads
**Then** `DonutBasicExample.razor` shows a minimal donut chart
**And** `DonutCenterTextExample.razor` demonstrates `<CustomGraphics>` with SVG `<text>` centered in the donut hole showing a total value
**And** `DonutCenterIconExample.razor` shows rendering a MudBlazor icon or image in the center
**And** `DonutLegendPositionExample.razor` demonstrates all `LegendPosition` enum values
**And** `DonutDynamicDataExample.razor` shows add/remove/randomize data operations with bound UI buttons

---

## Epic 6: HeatMap Chart Customization Guide

Readers can customize MudBlazor HeatMap charts — gradient palettes, custom cell content, label positioning, smooth gradients, and scale normalization.

### Story 6.1: HeatMap Overview & Gradient Customization

As a reader,
I want HeatMap examples showing gradient color control and basic configuration,
So that I can create meaningful heat map visualizations.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/heatmap`
**When** the page loads
**Then** `HeatMapBasicExample.razor` shows a minimal heatmap with `ChartSeries` and `XAxisLabels`
**And** `HeatMapGradientExample.razor` demonstrates `ChartPalette` with 1, 2, 3, and 5 color gradients
**And** `HeatMapSmoothGradientExample.razor` shows `EnableSmoothGradient` with seamless color blending
**And** property reference includes `ChartPalette`, `EnableSmoothGradient`, `ShowLabels`, `ShowToolTips`, `ValueFormatString`, `XAxisLabelPosition`, `YAxisLabelPosition`

### Story 6.2: HeatMap Custom Cells & Scale Control

As a reader,
I want examples of custom cell content and scale normalization in heatmaps,
So that I can create rich, informative heat map visualizations.

**Acceptance Criteria:**

**Given** the reader is on the HeatMap page
**When** they view the advanced section
**Then** `HeatMapCustomCellExample.razor` demonstrates `MudHeatMapCell` with custom `ChildContent` (icons, SVG, text)
**And** `HeatMapScaleExample.razor` shows `MinValue`/`MaxValue` for scale normalization
**And** an example demonstrates individual cell color override with `MudColor`
**And** an example shows `ValueFormatString` formatting patterns

---

## Epic 7: Sankey, Stacked Bar & Time Series Chart Guide

Readers can customize Sankey, Stacked Bar, and Time Series charts — node styling, edge opacity, bar width ratios, time label formatting, and label font CSS.

### Story 7.1: Sankey Chart Customization

As a reader,
I want Sankey chart examples showing node, edge, and label customization,
So that I can create styled flow visualizations.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/sankey`
**When** the page loads
**Then** `SankeyBasicExample.razor` shows a minimal Sankey with `Nodes` and `Edges`
**And** `SankeyNodeStyleExample.razor` demonstrates `NodeWidth`, `MinVerticalSpacing`, `OrderNodesByValue`
**And** `SankeyEdgeOpacityExample.razor` shows `EdgeOpacity` range (0-1)
**And** `SankeyHighlightExample.razor` demonstrates `HighlightOnHover` with `HighlightColor`
**And** `SankeyLabelExample.razor` shows `LabelFontSize`, `LabelPadding`, `ShowEdgeLabels`, `ShowNodeValues`
**And** property reference table covers all `NodeChartOptions` properties

### Story 7.2: Stacked Bar Chart Customization

As a reader,
I want Stacked Bar chart examples showing width control and annotations,
So that I can create comparative stacked visualizations.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/stackedbar`
**When** the page loads
**Then** `StackedBarBasicExample.razor` shows a minimal stacked bar chart
**And** `StackedBarWidthExample.razor` demonstrates `StackedBarWidthRatio` (0.1-1.0)
**And** `StackedBarColorExample.razor` shows per-series color assignment
**And** `StackedBarAnnotationExample.razor` demonstrates `<CustomGraphics>` for text annotations
**And** property reference covers `StackedBarWidthRatio`, `AxisChartOptions`

### Story 7.3: Time Series Chart Customization

As a reader,
I want Time Series chart examples showing time label formatting, markers, and grid lines,
So that I can create temporal data visualizations.

**Acceptance Criteria:**

**Given** the reader navigates to `/charts/timeseries`
**When** the page loads
**Then** `TimeSeriesBasicExample.razor` shows a minimal time series with `TimeSeriesChartSeries` and `TimeValue` data
**And** `TimeSeriesAreaExample.razor` demonstrates `LineDisplayType.Area` per series
**And** `TimeSeriesMarkersExample.razor` shows `ShowDataMarkers` with tooltip format customization (`DataMarkerTooltipTimeLabelFormat`, `DataMarkerTooltipTitleFormat`)
**And** `TimeSeriesFormatExample.razor` demonstrates `TimeLabelSpacing` with `TimeSpan` and rounding options
**And** `TimeSeriesGridLinesExample.razor` shows `YAxisLines`, `XAxisLines`, `YAxisRequireZeroPoint`, `MaxNumYAxisTicks`
**And** an example demonstrates label font size CSS customization via `::deep`
