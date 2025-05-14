# First example

We describe how to create your first example application using Introspector.
Make sure you have correctly installed Introspector as explained in the [Installation](Installation) section.

## Introspector demo

We are going to use the `IntrospectorDemo` class included in the `examples` package. 
This is its Java source code:


``` Java
package examples;
 
import introspector.Introspector;
import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;
import java.util.List;
import java.util.ArrayList;

public class IntrospectorDemo {
    public static void main(String... args) {
        RootClass myObject = new RootClass();
        new IntrospectorView("Introspector", "Tree", myObject);
    }
}

enum Color {
    red, blue, green
}

class RootClass {
    private final Color color = Color.red;
    private final Node childNode = new Node("Child1");
    private final List<String> stringChildren = new ArrayList<>();
    private final int integerChild;
    private final Person personRecord;


    RootClass() {
        int i;
        for (i = 2; i <= 10; i++)
            this.stringChildren.add("StrChild" + i);
        this.integerChild = i;
        this.personRecord = new Person(12, "Francisco", "Ortin");
}

    @Override
    public String toString() {
        return "Root node";
    }
}

class Node {
    private final String name;
    
    Node(String name) { this.name = name; }
    
    @Override
    public String toString() { return this.name; }
}

record Person(int id, String firstName, String lastName) {}
``` 

The `IntrospectorDemo` class creates an instance of the `RootClass` class and passes it to the 
`IntrospectorView` class, which is responsible for displaying the object structure 
in a graphical user interface (GUI). The instance of `RootClass` contains several fields,
including an enum, a list, a child `Node` object, an integer, and a record.

The `IntrospectorDemo.java` file can be compiled with the following command:

```bash
javac -cp <path_to_introspector_jar> IntrospectorDemo.java
```

where `<path_to_introspector_jar>` is the path to the Introspector `.jar` file you [downloaded](Installation).

Then, you can run the `IntrospectorDemo` application as follows (use `:` in Linux and macOS, and `;` in Windows):

```bash
java -cp <path_to_introspector_jar> examples.IntrospectorDemo
```

The following window is shown:

![Introspector demo application execution](imgs/screenshot-demo.png)

Now, you can explore the object structure by clicking on the nodes in the tree.

To see all the options available in the GUI, please read the [User's Guide](UsersGuide).
