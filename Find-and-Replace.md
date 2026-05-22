<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Where you can use search](#where-you-can-use-search)
- [Use search](#use-search)
<!-- END doctoc -->


Search data in CloudBeaver using the Find and Replace feature. It lets you quickly locate values, navigate results,
and update data without manual scanning.

![](images/search-and-replace.png)

## Where you can use search

In CloudBeaver, you can use it in:

- [SQL Editor](SQL-Editor)
- [Data Editor](Data-editor)
- [Value panel](Value-Panel)
- [Visual Query Builder](Visual-Query-Builder) ![](images/commercial.png 'Available only in PRO')

## Use search

1. Press <kbd>Ctrl+F</kbd> (Windows/Linux) or <kbd>Cmd+F</kbd> (macOS).

    > **Tip**: To close the panel, press <kbd>Esc</kbd>. 

2. Fine-tune your search.

    Use the toolbar to fine-tune your search and perform replacements:
    
    | Button          | Description                                 | Shortcut               |
    |-----------------|---------------------------------------------|------------------------|
    | **Aa**          | Toggle case sensitivity.                    |                        |
    | **ab**          | Match whole word.                           |                        |
    | .*              | Enable regular expressions.                 |                        |
    | **↑**           | Find previous search result.                | <kbd>Shift+Enter</kbd> |
    | **↓**           | Find next search result.                    | <kbd>Enter</kbd>       |
    | **▼**           | Toggle replace.                             |                        |
    | **Replace**     | Replace the selected result.                |                        |
    | **Replace all** | Replace all results in the current context. |                        |

> **Note**: In read-only tables, only Find is available.