# Architecture

The following package diagram shows the main components of Introspector:

![Architecture Diagram](imgs/architecture.png)

The façade for the non-visual API functionalities ([structural comparison](CompareObjectStructures) and 
[report generation](ReportGeneration)) is provided by the `Introspector` class in the `introspector` package.

The design of Introspector follows the Model View Controller (MVC) pattern, which promotes a separation of 
concerns in graphical applications, enhancing maintainability and extensibility. 
This architecture allows new features to be integrated with minimal impact on existing components. 

The following packages comprise the different elements of the MVC pattern:

* The `view` package provides all visualization features, rendering object structures, and enabling interactive 
comparisons in a user-friendly manner. Its main class, `IntrospectorView`, serves as the façade for
visualization configuration.

* The `model` package is responsible for managing the underlying object data structures. 
At its core, the `Node` interface declares the façade that all objects used for visualization and 
traversal must implement. Since Introspector imposes no restrictions on object structures 
(supporting Plain Old Java Objects or POJOs), the `NodeFactory` class generates wrapper objects
that implement `Node`, representing the original objects. 
  
  Various `Node` types exist, depending on the type of the original object. 
These nodes maintain links to the original objects, ensuring real-time updates to values and structures. 
The `model` package also includes the `IntrospectorModel` class, which acts as a façade for building `Node` 
data structures from any POJO. It can also perform deep cloning of object structures, 
enabling comparisons of the same data structure at different execution points.

* The `controller` package, the third element of the MVC pattern, serves as an intermediary between the 
`view` and `model` components, managing user interactions and synchronizing updates. 
Example classes include `CompareTreesController` for visual and programmatic tree comparisons, 
`ExportTreeController` for text and HTML report generation, and various other controllers responsible for 
handling view-triggered actions.

Additionally, the `traversal` package defines various methods for navigating object data structures. 
Traversal is essential for [tree comparisons](CompareObjectStructures), [report generation](ReportGeneration), 
and the [visual expansion of trees and graphs](UsersGuide). 
To prevent infinite loops in recursive structures, the traversal logic detects and manages cyclic references, ensuring efficient processing without redundant computations.

Finally, Introspector includes the `testing` and `examples` packages. 
The former performs unit testing of all the classes in the implementation, and the latter shows 
different examples of how Introspector could be used. 
Although both packages depend on other packages in the architecture, we do not show those relationships 
in the figure above for the sake of readability, due to their non-functional nature.

## More detailed documentation

The full class documentation can be consulted on the [documentation webpage](https://francisco-ortin.github.io/Introspector)
