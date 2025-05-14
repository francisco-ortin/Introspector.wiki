# Example uses of Introspector

Here, we describe different example uses of Introspector. 
All the examples used  are included in the `examples` package of the Introspector source code. 


<a id="multiple-trees"></a>
## Visualizing multiple trees

Introspector allows you to visualize multiple trees at the same time. 
In the `MultipleTreesExample` example, we visualize five trees in the same window:

``` Java
package examples;
 
import introspector.view.IntrospectorView;
import java.util.HashMap;
import java.util.Map;

public class MultipleTreesExample {

	public static void main(String... args) {
		// last parameter is false to avoid the visualization of the window => allows to add more trees and then setVisible(true)
		IntrospectorView view = new IntrospectorView("Introspector", "Tree 1", "String tree", 1024, 768, false);
		view.addTree("Tree 2",  1);
		view.addTree("Tree 3", new int[]{1, 2, 3, 4});
		view.addTree("Tree 4", new HashMap<>(Map.of("One", 1, "Two", 2)));
		view.addTree("Tree 5", new Person(12, "Francisco", "Ortin", new Person(13, "John", "Doe", "Anything")));
		view.setVisible(true);
	}
	
	record Person(int id, String firstName, String lastName, Object anything) {
	}
}
```
This is the output of the previous program:

![Multiple trees](imgs/example-multiple-trees.png)

