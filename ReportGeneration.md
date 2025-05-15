# Report generation

Introspector can generate reports in both text and HTML formats for later analysis, both visually and programmatically.

## Visual report generation

To generate a report for a subtree:

1. Select the root node of the subtree you want to export.
2. Then you either:
   * Click on the *export to HTML* or *export to text* buttons in the [toolbar](UsersGuide#tool-bar).
   * Right-click on the selected node and select either *export to HTML* or *export to text* from the [contextual menu](UsersGuide#contextual-menu).

In the first step, if now tree is selected, the whole tree is exported.

<a id="programmatic"></a>
## Programmatic report generation

Introspector can also be used as an API to save runtime object structures
into an HTML or txt file. To store the data structure pointed by the `myObject` reference, just write:

``` Java
    Introspector.writeTreeAsTxt(rootObject, "Tree", "out/output.txt");
    Introspector.writeTreeAsHtml(rootObject, "Tree", "out/output.html");
``` 

The code above stores all the information of the object structure pointed by `rootObject` in the `out/output.txt` and `out/output.html` files.
It includes the object representation produced by the `toString()` method of each object.
To create a short report, you can use the fourth `allInfo` parameter upon invocation:

``` Java
    Introspector.writeTreeAsTxt(rootObject, "Tree", "out/output.txt", false);
    Introspector.writeTreeAsHtml(rootObject, "Tree", "out/output.html", false);
``` 

Report generation has to deal with [cycles](Examples#cycles) and [alias](Examples#alias) references, as mentioned on the [examples](Examples) page.

## Object structure comparsion

You can take a look at how two different [subtrees can be compared](CompareObjectStructures) using Introspector, both visually and programmatically.
