<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Theme settings](#theme-settings)
- [Shortcuts](#shortcuts)
- [Skip navigation](#skip-navigation)
- [Screen readers support](#screen-readers-support)
  - [Structure and navigation](#structure-and-navigation)
- [CloudBeaver Views and wizards](#cloudbeaver-views-and-wizards)
  - [Database Navigator](#database-navigator)
  - [New connection](#new-connection)
  - [Properties Editor](#properties-editor)
  - [SQL Editor](#sql-editor)
  - [Data Editor](#data-editor)
  - [ER Diagrams](#er-diagrams)
<!-- END doctoc -->


CloudBeaver offers you the ability to use most of its features with a keyboard and screen readers. Here you will find
guidelines on how to utilize CloudBeaver effectively without a mouse, ensuring accessibility for all users. This
includes options for theme customization, shortcuts and support for screen readers.

## Theme settings

You can customize the appearance of CloudBeaver by adjusting the theme settings. This allows you to synchronize the
theme with your system settings or choose from a light or dark theme based on your preference. For more information,
see [Preferences](Local-Preferences).

> **Tip**: Consider using browser extensions for high contrast themes for even more customization options.

## Shortcuts

Use keyboard shortcuts to improve your efficiency in CloudBeaver. For a detailed list of shortcuts, see 
[Shortcuts](Shortcuts).

## Skip navigation

When the page loads, press <kbd>Tab</kbd> once to show a skip navigation panel. It lets you jump to a main section
without tabbing through menus and other controls.

Three destinations are available:

- **Skip to Navigator** - moves focus to the [Database Navigator](Database-Navigator).
- **Skip to Main Content** - moves focus to the editor area, or to the Welcome screen if no tabs are open.
- **Shortcuts** - opens the keyboard shortcuts dialog.

Use <kbd>Tab</kbd> to switch between links, and press <kbd>Enter</kbd> to jump to the selected section. After the last
link, <kbd>Tab</kbd> returns focus to the CloudBeaver header.

## Screen readers support

CloudBeaver is compatible with screen readers, which helps users navigate and interact with the interface effectively.
The platform adheres to web accessibility guidelines and supports major screen readers.

To navigate with a screen reader, use the <kbd>Tab</kbd> key to move the focus forward between elements. Use <kbd>
Shift + Tab</kbd> to move the focus backward.

> **Note**: CloudBeaver is tested primarily with screen readers like VoiceOver and JAWS.

### Structure and navigation

CloudBeaver is structured into several components, referred to as Views, such as the
[**Database Navigator**](Database-Navigator), [**SQL Editor**](SQL-Editor), and [**Data Editor**](Data-editor).
Each View contains a [**Toolbar**](CloudBeaver-overview#toolbar) with multiple buttons and features horizontal and
vertical tabs for navigating between and within these Views.

To navigate within CloudBeaver using a screen reader, use the <kbd>Tab</kbd> key to move focus across interactive
elements like buttons and tabs. Use arrow keys to move horizontally or vertically between tabs and toolbar options.

When you focus on any interface object, such as a table, column, tab, or cell, you can open the Context menu to
access available actions for that object. To open the Context menu, navigate to the context menu button using the
<kbd>Tab</kbd> key and press <kbd>Enter</kbd>.

When you are within a text area, such as the **SQL Editor** or a **Value Panel**, the behavior of the <kbd>Tab</kbd> key
changes. Instead of navigating to the next interactive element, pressing <kbd>Tab</kbd> will insert an indent in the
typed text. To navigate out of the text area, press <kbd>Tab</kbd> + <kbd>Esc</kbd>.

## CloudBeaver Views and wizards

Learn how to use the most popular Views in CloudBeaver, focusing on navigation and operation with keyboard shortcuts and
screen readers.

### Database Navigator

The **Database Navigator** lets you see and manage your database connections and their objects. Use the arrow keys to
move between items and press <kbd>Enter</kbd> to open or close them.

See [Database Navigator shortcuts](Shortcuts#database-navigator).

### New connection

To create a [New Connection](Create-Connection), navigate to **Connection -> New Connection** in the top toolbar
using keyboard, and select **Database Connection**.

### Properties Editor

The **Properties Editor** shows information about the selected database object. You can move through the properties
using the <kbd>Tab</kbd> key or the arrow keys.

### SQL Editor

The **[SQL Editor](SQL-Editor)** is where you write and run your SQL scripts. Open it by choosing **Open SQL Editor**
from the top toolbar and execute commands with <kbd>Ctrl</kbd>+<kbd>Enter</kbd>.

See [SQL Editor shortcuts](Shortcuts#sql-editor).

### Data Editor

When you focus on the first cell of the [Data Editor](Data-editor) in the result set, screen readers will tell you
the table and column name. As you move to different cells, it will announce any change in column names.

See [Data Viewer shortcuts](Shortcuts#data-editor).

### ER Diagrams

ER Diagrams are readable with screen readers, which will give you feedback as you move through different parts of the
diagram. For more information, see [ER Diagrams](Entity-Diagrams).