<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Tabs](#tabs)
- [Content area](#content-area)
<!-- END doctoc -->


### Overview

The Database object editor, or Metadata editor, is a general-purpose tool that provides a comprehensive interface for
working with various database objects such as tables, views, and schemas. It includes several key components that help
you interact with database objects:

- **Tabs**: Provide access to specific editors, such as Properties, Data, and Diagrams.
- **Content area**: Shows detailed information about the selected object.
- **Toolbar**: Offers tools specific to each tab to streamline tasks.

To open the Metadata editor for an object, in the [Database Navigator](Database-Navigator):

* Double-click the database object.
* Click the database object and choose **Open**.

![](images/properties_editor/metadata-editor.png)

### Tabs

| **Tab**                                                 | **Description**                                                                              |
|---------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [**Properties**](Properties-Editor)                  | Available for all objects, shows the properties of the database object and its sub-entities. |
| [**Data**](Data-editor)                              | Appears for tables and views, represents the Data Editor.                                    |
| [**ER Diagram**](Entity-Diagrams) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>  | Appears for tables and schemas, displays ERD (Entity-Relationship Diagrams).                 |

### Content area

The Content Area is key part of the Metadata editor. The Content Area shows information about a database
object and things like its sub-parts or DDL.