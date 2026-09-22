# Example of changing the background and text colors in the Syncfusion Blazor HeatMap component

## Overview

This sample demonstrates how to customize the appearance of a Syncfusion [Blazor HeatMap](https://www.syncfusion.com/blazor-components/blazor-heatmap-chart) by changing ext colors. The implementation uses CSS styling to modify the HeatMap background and applies text color customization through HeatMap text-style components for the title, axis labels, and legend. This approach is useful when creating dark-themed dashboards, improving accessibility, or aligning HeatMap visualizations with application branding requirements.

## Key Features

- Uses the `SfHeatMap` component to display HeatMap data.
- Binds the HeatMap to a two-dimensional integer array data source.
- Configures `HeatMapCellSettings` with `ShowLabel="true"` to display values inside HeatMap cells.
- Uses `TileType="CellType.Rect"` to render rectangular HeatMap cells.
- Changes the HeatMap title color through the `HeatMapTitleTextStyle` component and its `Color` property.
- Customizes x-axis label colors using `HeatMapXAxisTextStyle` and the `Color` property.
- Customizes y-axis label colors using `HeatMapYAxisTextStyle` and the `Color` property.
- Customizes legend text color using `HeatMapLegendTextStyle`.
- Changes the HeatMap background color using a CSS style that targets the HeatMap border element.
- Demonstrates how HeatMap styling can be combined with component-level text formatting settings to create a consistent visual theme.

## Prerequisites

- Visual Studio 2022 or Visual Studio Code
- .NET SDK compatible with the project's target framework

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the solution file:

   `Sample.sln`

3. Restore all NuGet packages.
4. Build the solution.
5. Run the application using **Ctrl+F5**.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory containing `Sample.csproj`.

```bash
dotnet restore
dotnet run
```

4. Open the local application URL displayed in the application output window.

## Project Structure

- `Pages/Index.razor` — contains the `SfHeatMap` implementation, text-style configuration, HeatMap data initialization, and CSS-based background customization.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to this feature, see https://help.syncfusion.com/chart-sdk/blazor/heatmap-chart/appearance

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.