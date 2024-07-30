<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Spatial data viewer](#spatial-data-viewer)
<!-- END doctoc -->


Spatial data, often represented as either geometric or geographical values, can be visualized on a map or graph. A geometric object is typically composed of a sequence of points that define its shape. For a more comprehensive understanding of spatial data, you can refer to this [detailed explanation](https://en.wikipedia.org/wiki/Spatial_database).

CloudBeaver's support of spatial data covers the following databases:
- PostgreSQL (PostGIS)
- Greenplum
- CockroachDB
- MySQL
- MariaDB
- SQLite (GeoPackage)
- H2GIS
- SAP HANA
- DuckDB
- Redshift
- Exasol
- Altibase
- BigQuery <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Oracle <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- SQL Server <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- Snowflake <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- AlloyDB <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

## Spatial data viewer

![Data viewer GIS](https://github.com/dbeaver/cloudbeaver/wiki/images/Value-panel-gis.png)

If you click on an object on the map, the following data (strings, numbers, dates etc.) from every other column in the corresponding row will be displayed.<br>

![GIS Object info](https://github.com/dbeaver/cloudbeaver/wiki/images/Value-panel-gis-object-info.png)