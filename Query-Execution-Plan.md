<!-- frontmatter client=Web description="Learn to view query execution plans in CloudBeaver. Analyze SQL performance and efficiency visually with the execution plan tree viewer." -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [View execution plan](#view-execution-plan)
<!-- END doctoc -->


If your database driver supports it, you can view the execution plan for a query:

## View execution plan

- Press <kbd>Shift+Ctrl+E</kbd> (<kbd>Shift+CMD+E</kbd> on macOS)
- Or click **Explain execution plan** (![Execution Plan Button](images/Execution-plan-button.png)) on the main toolbar

The execution plan opens in a new result tab as a query execution tree. It helps you estimate whether the query or
script is efficient.

> **Tip**: Click any row in the plan to view detailed statistics in the panel on the right.

![](images/Execution-plan.png)