<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Spatial data viewer](#spatial-data-viewer)
  - [Abilities of the Spatial data viewer](#abilities-of-the-spatial-data-viewer)
<!-- END doctoc -->


### Overview

CloudBeaver supports the visualization and management of spatial data. Spatial data, which includes geographic locations
and geometric shapes.

Spatial data, often represented as either geometric or geographical values, can be visualized on a map or graph. A
geometric object is typically composed of a sequence of points that define its shape. For a more comprehensive
understanding of spatial data, you can refer to this [detailed explanation](https://en.wikipedia.org/wiki/Spatial_database).

CloudBeaver's support of spatial data covers the following databases:

- PostgreSQL (PostGIS)
- Greenplum <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- CockroachDB <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- MySQL
- MariaDB
- SQLite (GeoPackage)
- H2GIS <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- SAP HANA <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- DuckDB
- Redshift <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Exasol <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Altibase <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- BigQuery <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Oracle <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- SQL Server <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Snowflake <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- AlloyDB <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

### Spatial data viewer

To access the spatial data viewer, select one or more rows containing GIS data from your table. After selecting the
rows, open the Value Panel to display the selected spatial data on a map. For more information, see [Value Panel](Value-Panel).

![](images/panels/spatial/Value-panel-gis-object-info.png)

#### Abilities of the Spatial data viewer

- **Zooming:** Allows you to zoom in and out to tailor the map view, using either the mouse wheel or the on-screen
  icons.
- **Map display options:** You can choose between street or topography map view.
- **Data interaction:** When you click on a spatial object on the map, CloudBeaver displays associated information from
  every other column in the corresponding row.
- **Coordinate Reference System (CRS) selection:** A dropdown menu in the viewer allows you to select the appropriate
  CRS for your data. For more information about CRS,
  see [Spatial reference system](https://en.wikipedia.org/wiki/Spatial_reference_system).