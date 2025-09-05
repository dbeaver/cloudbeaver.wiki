<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Creating Charts in the SQL Editor](#creating-charts-in-the-sql-editor)
- [Creating Charts in the Data Editor](#creating-charts-in-the-data-editor)
- [Creating Charts in the Grouping Panel](#creating-charts-in-the-grouping-panel)
- [Editing Chart settings](#editing-chart-settings)
  - [Setting Axis X](#setting-axis-x)
  - [Setting Axis Y](#setting-axis-y)
  - [Setting other options](#setting-other-options)
<!-- END doctoc -->

### Overview

The default grid view of query results may look unremarkable. Use CloudBeaver's Charts feature to transform your
`SELECT` queries into colorized Charts. You can visualize data in **Bar**, **Line**, or **Pie** formats.

Create a chart directly in the [SQL Editor](SQL-Editor), [Data Editor](Data-editor)
or [Grouping Panel](Grouping-Panel).

### Creating Charts in the SQL Editor

![](images/charts/line-chart.png)

To create a chart in the **SQL Editor**:

1. Run your query.
2. Click the **Charts** button on the left toolbar in the result area.
3. Your data will appear as a chart.

### Creating Charts in the Data Editor

![](images/charts/bar-chart.png)

To visualize data from Data Editor:

1. (Optional) Sort and filter your data using the [filters](Data-Filters).
2. Click the **Charts** button in the **Data Editor**'s left toolbar.
3. Your data will appear as a chart.

> **Note**: By default, the data for Y-axis is taken from the first column of the table containing numeric values.

### Creating Charts in the Grouping Panel

![](images/charts/pie-chart.png)

To create charts from grouped data:

1. Group your data in the **Grouping Panel**.
2. Click the **Charts** button.
3. Your data will appear as a chart.

### Editing Chart settings

![](images/charts/chart-settings.png)

To edit your chart:

1. Click the **Configure** button in the bottom menu.
2. Adjust settings in the dialog box that appears.

#### Setting Axis X

* From the **Column** dropdown, select a column for the X-axis.
* Name the X-axis in the **Label** field.

#### Setting Axis Y

* Choose a column for the Y-axis from the **Column** dropdown.
* Label the Y-axis in the **Label** field.

#### Setting other options

You can also set the following chart options:

| **Setting**            | **Description**                                           |
|------------------------|-----------------------------------------------------------|
| **View as**            | Select visualization type: **Bar**, **Line**, or **Pie**. |
| **Sample Count**       | Set the maximum number of columns to use in the chart.    |
| **Row Count**          | Limit the number of rows to include in the chart.         |
| **Aggregate Function** | Choose a function for data aggregation on the Y-axis.     |
|                        | **AVG** - Calculates the average of the values.           |
|                        | **SUM** - Sums up all the values.                         |
|                        | **FIRST** - Displays the first value.                     |
|                        | **LAST** - Shows the last value.                          |
|                        | **COUNT** - Counts all the values.                        |
|                        | **MIN** - Finds the minimum value.                        |
|                        | **MAX** - Identifies the maximum value.                   |