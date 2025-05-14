# Example uses of Introspector

Here, we describe different example uses of Introspector. 
All the examples used  are included in the `examples` package of the Introspector source code. 


<a id="ast-example"></a>
## AST visualization

Compilers and interpreters usually use an Abstract Syntax Tree (AST) to represent the structure of the source code.
Introspector can be used to visualize the AST of a Java program.
In the `ASTExample` example, we visualize the structure of an example synthetic AST to see how to use it for that purpose.
This is an excerpt of the code in `ASTExample`:

``` Java
package examples;

import java.util.*;

import examples.ast.*;
import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;

/**
 * Shows how to use Introspector to represent an Abstract Syntax Tree (AST) used in most compilers.
 */
public class ASTExample {

	/**
	 * <p>This method creates the AST for the following program:</p>
	 * <pre>
	 * read a,b;
	 * a = (-b+3)*c;
	 * write a,c*2;
	 * </pre>
	 * @return the root of the AST
	 */
	public static ASTNode createTree() {
		Statement s1, s2, s3, s4, s5;
		// * First line
		s1 = new Read(1, 1, new Variable(1, 6, "a"));
		s2 = new Read(1, 1, new Variable(1, 8, "b"));
		// * Second line
		s3 = new Assignment(2, 1, new Variable(2, 1, "a"),
				new BinaryExpression(2, 10, "*",
						new BinaryExpression(2, 8, "+",
								new UnaryExpression(2, 6, "-",
										new Variable(2, 7, "b")),
								new IntLiteral(2, 9, 3)),
						new Variable(2, 11, "c")));
		// * Third line 
		s4 = new Write(3, 1, new Variable(3, 7, "a"));
		s5 = new Write(3, 1,
				new BinaryExpression(3, 10, "*",
						new Variable(3, 9, "c"),
						new IntLiteral(3, 11, 2)));
		// * Builds and returns the AST
		List<Statement> list = new ArrayList<>(Arrays.asList(s1, s2, s3, s4, s5));
		return new Program(1,1, list);
	}

	public static void main(String[] args) {
		ASTNode tree = createTree();
		IntrospectorModel model = new IntrospectorModel("AST", tree);
		new IntrospectorView("Introspector", model);
	}

}
```

This is the output of the previous program:

![AST example](imgs/example-ast.png)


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



<a id="multiple-trees"></a>
## Cycles

When expanding all the nodes of a tree and generating HTML and text representation of object structures,
Introspector has to deal with cycles in the object structure, since object structures are actually graphs.
For this reason, Introspector detects cycles in the object structure.

Given the following code in `CycleExample`:

``` Java
package examples;

import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;

public class CycleExample {
	
	public static void main(String... args) {
		IntrospectorModel model = new IntrospectorModel("Root", new Root());
		new IntrospectorView("Tree", model);
	}

	static class NodeA { public  NodeB b; }

	static class NodeB { public  NodeC c; }

	static class NodeC {
		// cycle
		public  NodeA a;
	}

	static class Root {
		private final NodeA a;

		Root() {
			this.a = new NodeA();
			this.a.b = new NodeB();
			this.a.b.c = new NodeC();
			this.a.b.c.a = this.a;  // cyclic reference (graph)
		}
	}
}
```

We can see how NodeA is linked to NodeB and NodeB is linked to NodeA, creating a cycle in the object structure.
When we press the *expand all the nodes* button, we can see how the cycle is detected 
Introspector stops expanding the nodes in the cycle:

![Example cycle](imgs/example-cycle.png)

DECIR CÓMO MOSTRAMOS LOS CICLOS EN HTML Y TXT

## Report generation and object structure comparison

Introspector allows you to generate reports of the object structure in HTML or text format.
It also allows you to compare two object structures and generate a report of the differences between them.
In the following pages, you can see examples about [report generation](ReportGeneration) 
and [object structure comparison](CompareObjectStructures).


