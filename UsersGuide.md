# Introspector user's guide

We will describe the main features of Introspector in this document. For that purpose, we will use the 
example `IntrospectorDemo` included in the `examples` package and described [here](FirstExample.md).

## Main window

The main window of Introspector is shown below:

![Main window](imgs/main-window.png)

The main window is divided into three sections:

<a id="tool-bar"></a>
### Tool bar

On the top of the window, there is a tool bar with several buttons that allow you to perform different actions:

![Toolbar](imgs/tool-bar.png)

1. The first button allows you to expand the whole tree.
2. The second button [exports to HTML](ReportGeneration) the selected node as a root node of the subtree. The whole tree is exported if no node is selected.
3. The third button behaves like the second one but [exports](ReportGeneration) the selected tree as a text file.
4. The fourth button allows you [compare two selected trees](CompareObjectStructures).

### Tree representation

The central part of the window shows the tree representation of the object structure. 
This part can be divided in more parts because Introspector allows you to [show several trees at the same time](CompareObjectStructures).

![Middle window](imgs/middle-window.png)

On the left, you can see the tree representation of the object passed to the `IntrospectorView` constructor. 
For each node, the following information is shown:

1. The name of the node (for all the nodes but the root note, it is the name of the field in the parent object).
2. The dynamic type of the node (e.g., `int`, `String`, `Person`, etc.).
3. If the type of the node is built-in (e.g., `int`, `char`, `double`, etc.), it is shown the value of the node (e.g., `1`, `a`, `33.2`, etc.)

If one node is selected, the right part of the window shows the details of the selected node. Namely, it calls its `toString()` method and shows the returned value.
Just on the toop of the right part, there is a label showing the dynamic type of the selected object, including its package name.

### Status bar

Just on the button of the window, there is a status bar that shows the current status of the application.

<a id="status-bar"></a>
![Status bar](imgs/status-bar.png)

This bar is used to show serveral messages for the user. For example, when a [document has been exported](ReportGeneration) or
the result of the [comparison of two trees](CompareObjectStructures).

<a id="contextual-menu"></a>
## Contextual menu

The contextual menu is shown when you right-click on a node in the tree representation.

![Contextual menu](imgs/contextual-menu.png)

The contextual menu allows you to perform several actions on the selected node:

1. Recursively expand all the children of the selected node.
2. Export the selected subtree to an HTML document.
3. Export the selected subtree to a text file.
4. Unselect the selected node (useful when you want to [compare two subtrees](CompareObjectStructures)).
5. Compare the selected subtree with another selected subtree (only two subtrees should be selected).

## More examples

Now that you know how to use Introspector, you can see [more examples](Examples) of its usage.


