<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Open diagram](#open-diagram)
- [Diagram editor](#diagram-editor)
- [Toolbar](#toolbar)
- [Diagram settings](#diagram-settings)
  - [Notations](#notations)
- [Export diagram](#export-diagram)
<!-- END doctoc -->


In CloudBeaver, you can use entity relationship diagrams to explore database structure and analyze relationships
between tables. Diagrams display entities, attributes, and connections between them.

The diagram editor lets you highlight related objects, rearrange entities, change the display, and export the diagram.
The toolbar provides layout, zoom, settings, and export actions.

![](images/erd/erd.png)

## Open diagram

You can open a diagram for a table or a database schema:

1. In **Connections**, open a table or schema.
2. Select the **Diagram** tab (![](images/erd/diagram-tab.png)).

## Diagram editor

In the diagram editor, you can:

- Select an entity to highlight it and its relationships.
- Select a relationship to highlight it.
- Drag entities to rearrange the diagram.
- Click the table header to open the entity in the Data editor.

![](images/erd/erd-relation.png)

## Toolbar

Select an action on the toolbar at the bottom of the diagram.

| Action       | Description                                                                     |
|--------------|---------------------------------------------------------------------------------|
| **Layout**   | Automatically arranges entities on the diagram                                  |
| **Zoom in**  | Increases the diagram scale                                                     |
| **Zoom out** | Decreases the diagram scale                                                     |
| **Settings** | Opens the [diagram settings](#diagram-settings)                                 |
| **Export**   | Opens the dialog for [exporting the diagram](#export-diagram) as `PNG` or `SVG` |

## Diagram settings

Select **Settings** on the toolbar to customize how entities and relationships appear.

![](images/erd/entity-diagram-settings.png)

| Setting            | Description                                                     |
|--------------------|-----------------------------------------------------------------|
| **Show data type** | Shows each attribute's data type                                |
| **Show Icon**      | Shows an icon that represents each attribute's data type        |
| **Notation**       | Sets the relationship notation to **IDEF1X** or **Simple**      |

### Notations

To make complex schemas easier to read, you can control how relationships are drawn and interpreted.

- **IDEF1X** (default): Highly recommended for designing relational databases. It places a strong emphasis on detailing
  entity relationships and constraints. For more information,
  see [IDEF1X Notation](https://www.softwaregems.com.au/Documents/Documentary%20Examples/IDEF1X%20Notation.pdf).
- **Simple**: Displays relationships as arrows between entities.

> For information on setting the maximum number of displayed entities and attributes, see
> [Managing preferences](Managing-Preferences#diagram).

## Export diagram

Select **Export** on the toolbar, choose `PNG` or `SVG`, and select whether to use a transparent background. Select **Export**
to save the diagram.

![](images/erd/erd-export.png)