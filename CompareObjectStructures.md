# Object structure comparison

Introspector can be used to compare two different (sub)trees, both visually and programmatically.
Alternatively, you can compare the same object structure in two different points of execution.
This feature is useful to check how an object structure changes over time.

## Visual object structure comparison

To compare the structure of two subtrees:

1. Make Introspector visualize at least two trees (see an example of how to do it in [this code](Examples#multiple-trees)).
2. Select the root node of the first subtree you want to compare.
3. Select the root node of the second subtree you want to compare. Make sure you have exactly two trees selected (use the *unselect node* option of the [contextual menu](UsersGuide#contextual-menu) if you need to unselect any node).
4. Then you either:
    * Click on the *compare trees* button in the [toolbar](UsersGuide#tool-bar).
    * Right-click and select *compare trees* from the [contextual menu](UsersGuide#contextual-menu).

The following code is an excerpt of `TwoTreesComparisonVisualExample` that compares two trees:

``` Java
package examples;

import introspector.Introspector;
import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class TwoTreesComparisonVisualExample {

	public static void main(String... args) {
		RootClass tree1 = new RootClass();
		IntrospectorView view = new IntrospectorView("Introspector", "Tree 1", tree1, 1024, 768, false);
		RootClass tree2 = new RootClass();
		tree2.color = Color.blue; // Change the color of the root node
		tree2.stringChildren.set(4, "new value"); // change the value of one array element
		tree2.integerChild = -1; // Change the integer child
		tree2.personRecord = new Person(12, "Francisco", "Soler", Map.of("One", 1, "Two", 2)); // Change the person record
		// add the second tree to allow tree comparison
		view.addTree(new IntrospectorModel("Tree 2", tree2));
		// by showing the window, we allow the user to compare the trees
		view.setVisible(true);
	}
}
```

If we select the two trees and press the *compare trees* button, we will see the differences between the 
two trees highlighted in red (if they have the same structure, it is indicated in the [status bar](UsersGuide#status-bar)):

![Tree comparion](imgs/example-same-tree-comparison.png)

## Programmatic tree comparison

Introspector can also be used as an API to compare two object structures programmatically. 
The result of the comparison is stored in an HTML or text file. Both tree structures are stored in two output files, similar to the [report generation](ReportGeneration) process.
In text files, modified and added nodes are marked with `**`; while in HTML files, they are displayed in red.
If a node is deleted from one tree, the old node in the other tree will be marked as new.

The following code is the `TwoTreesComparisonAPIExample` that compares two different trees:

``` Java
package examples;

import introspector.Introspector;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class TwoTreesComparisonAPIExample {

	public static void main(String... args) {
		RootClass tree1 = new RootClass();
		RootClass tree2 = new RootClass();
		tree2.color = Color.blue; // Change the color of the root node
		tree2.stringChildren.set(4, "new value"); // change the value of one array element
		tree2.stringChildren.add("new child"); // add a new child
		tree2.integerChild = -1; // Change the integer child
		tree2.personRecord = new Person(12, "Francisco", "Soler", Map.of("One", 1, "Two", 2)); // Change the person record

		// textual comparison of the trees: changed nodes appear between ** and **
		// complete information including toString
		Introspector.compareTreesAsTxt(tree1, tree2, "out/full-output1.txt", "out/full-output2.txt");
		// simple information (the allInfo parameter is set to false)
		Introspector.compareTreesAsTxt(tree1, tree2, "out/simple-output1.txt", "out/simple-output2.txt", false);
		// the same functionality with HTML output
		// complete information including toString
		Introspector.compareTreesAsHtml(tree1, tree2, "out/full-output1.html", "out/full-output2.html");
		// simple information (the allInfo parameter is set to false)
		Introspector.compareTreesAsHtml(tree1, tree2, "out/simple-output1.html", "out/simple-output2.html", false);
	}
}
``` 

We can see how differences are highlighted in the output text files with the characters `**`: 

```text
Tree1 (RootClass): Root node.
|- **color** (Color): red.
|- childNode (Node): Child1.
|  |- name (String): Child1.
|- **stringChildren** (ArrayList): [StrChild2, StrChild3, StrChild4, StrChild5, StrChild6, StrChild7, StrChild8, StrChild9, StrChild10].
|  |- stringChildren[0] (String): StrChild2.
|  |- stringChildren[1] (String): StrChild3.
|  |- stringChildren[2] (String): StrChild4.
|  |- stringChildren[3] (String): StrChild5.
|  |- **stringChildren[4]** (String): StrChild6.
|  |- stringChildren[5] (String): StrChild7.
|  |- stringChildren[6] (String): StrChild8.
|  |- stringChildren[7] (String): StrChild9.
|  |- stringChildren[8] (String): StrChild10.
|- **integerChild** (Integer): 11.
|- personRecord (Person): Person[id=12, firstName=Francisco, lastName=Ortin, anything=null].
|  |- id (Integer): 12.
|  |- firstName (String): Francisco.
|  |- **lastName** (String): Ortin.
|  |- **anything** (Object): null.
```

```text
Tree2 (RootClass): Root node.
|- **color** (Color): blue.
|- childNode (Node): Child1.
|  |- name (String): Child1.
|- **stringChildren** (ArrayList): [StrChild2, StrChild3, StrChild4, StrChild5, new value, StrChild7, StrChild8, StrChild9, StrChild10, new child].
|  |- stringChildren[0] (String): StrChild2.
|  |- stringChildren[1] (String): StrChild3.
|  |- stringChildren[2] (String): StrChild4.
|  |- stringChildren[3] (String): StrChild5.
|  |- **stringChildren[4]** (String): new value.
|  |- stringChildren[5] (String): StrChild7.
|  |- stringChildren[6] (String): StrChild8.
|  |- stringChildren[7] (String): StrChild9.
|  |- stringChildren[8] (String): StrChild10.
|  |- **stringChildren[9]** (String): new child.
|- **integerChild** (Integer): -1.
|- personRecord (Person): Person[id=12, firstName=Francisco, lastName=Soler, anything={One=1, Two=2}].
|  |- id (Integer): 12.
|  |- firstName (String): Francisco.
|  |- **lastName** (String): Soler.
|  |- **anything** (MapN): {One=1, Two=2}.
|  |  |- anything[One] (Integer): 1.
|  |  |- anything[Two] (Integer): 2.
```

A similar view is produced in the HTML output files, where differences are highlighted in red:

![HTML tree 1](imgs/example-html-tree1.png)

![HTML tree 2](imgs/example-html-tree2.png)


### Comparison algorithm

Introspector considers two nodes as equal when the following two conditions are met:

1. They must have the exact same type (their `Class` objects are compared with the `==` operator).
2. Their values must be equal (the `equals` method is used to compare the values).

The string returned by the `toString` method of the objects is not used to compare the values of the nodes.

In this way, when a node is modified, added, or deleted, the comparison algorithm will detect the change 
and highlight it in the output files. Notice that addition and deletion are only allowed for collections 
(e.g., lists, sets, and maps) because Java does not provide intercession, i.e., the structure
of the objects cannot be modified at runtime (fields cannot be added or removed).

### Cycles and aliases

Object structures are actually graphs, so, as we discussed in the [cycles](Examples#cycles)
and [alias](Examples#alias) sections, cycles should be detected and handled upon comparison.
The comparison algorithm implemented in Introspector stores the results of the previous comparisons
while traversing two object structures. In this way, when a cycle or alias is detected, 
comparison of those nodes is not performed, returning the previously stored results.


## Tree comparison over time

Introspector shows the object structure in real-time. This means that if you modify the object structure,
the changes are reflected in the tree representation. However, the user may want to compare the same object structure at two different points of execution.
For this purpose, Introspector allows you to clone the object structure.

Object cloning is performed by passing `true` as the third parameter (called `deepClone`) of the `IntrospectorModel` constructor.
What follows is the source code of `SameTreeComparisonOverTimeExample` that compares the same tree at two different points of execution,
both visually and programmatically:

``` Java
package examples; 

import introspector.Introspector;
import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;

import java.util.ArrayList;
import java.util.List;

/**
 * Example and simple use of Introspector showing how to compare the same tree at different times.
 */
public class SameTreeComparisonOverTimeExample {

	/**
	 * Main method that creates two trees and compares them.
	 */
	public static void main(String... args) {
		List<Object> list = new ArrayList<>();
		list.add("One");
		list.add(2);
		list.add(3.0);
		String [] array = {"Four", "Five", "Six"};
		list.add(array);
		// We must tell Introspector that the tree should be cloned; otherwise, the same tree would be shown twice
		// We do so by passing true as the third parameter (deepClone)
		IntrospectorModel tree1 = new IntrospectorModel("Tree 1", list, true);
		IntrospectorView view = new IntrospectorView("Introspector", tree1, false);
		// we now modify the tree
		array[1] = "Five modified";
		// the second one does not need to be cloned (otherwise, we would have to use IntrospectorModel("Tree 2", list, true))
		view.addTree("Tree 2", list);
		view.setVisible(true);

		// we can also compare the trees programmatically, using Introspector as an API
		// textual comparison of the trees: changed nodes appear between ** and **
		// complete information
		Introspector.compareTreesAsTxt(tree1, list, "out/full-output1.txt", "out/full-output2.txt");
		// simple information
		Introspector.compareTreesAsTxt(tree1, list, "out/simple-output1.txt", "out/simple-output2.txt", false);
		// the same functionality with HTML output
		// complete information
		Introspector.compareTreesAsHtml(tree1, list, "out/full-output1.html", "out/full-output2.html");
		// simple information
		Introspector.compareTreesAsHtml(tree1, list, "out/simple-output1.html", "out/simple-output2.html", false);
	}
}
```

The `tree1` variable is a deep clone of the `list` variable that stores the object structure at a certain point of execution (cloning is achieved by passing `true` as the third parameter to the `IntrospectorModel` constructor).
The `tree1` variable is passed to the `IntrospectorView` constructor, which is responsible for displaying the object structure.
Then, the `array` variable is modified, and the `list` variable is added to the view via `addTree`. In this way, 
the same tree can be compared at two different points of execution, showing that one value in the array has been changed.

![Tree comparion over time](imgs/example-tree-comparison-over-time.png)


Do you fancy taking a look at an example showing that Introspector is [source-code and language agnostic](SourceCodeAndLanguageAgnostic)?


