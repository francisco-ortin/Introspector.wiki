# User's manual

[Introspector](https://github.com/francisco-ortin/Introspector) is a general-purpose, 
language-agnostic tool that provides interactive visualization 
of any runtime object data structure on the Java platform. Unlike existing tools, 
[Introspector](https://github.com/francisco-ortin/Introspector) 
does not require source code access, supports real-time visualization, and enables automated structural 
comparisons of object graphs at different execution points. 
Additionally, it allows for report generation in both text and HTML formats.
[Introspector](https://github.com/francisco-ortin/Introspector) is designed to be lightweight, 
integrating seamlessly into any Java application via its JAR file, 
not requiring entering debug mode with the corresponding runtime performance overhead of other 
JDPA-based approaches. Introspector has been successfully applied in multiple domains, 
including software development, education, and scientific research. 

## Features

These are the main functionalities provided by [Introspector](https://github.com/francisco-ortin/Introspector):

1. Runtime visualization of object structures. By passing the root object, [Introspector](https://github.com/francisco-ortin/Introspector) dynamically visualizes the real-time memory representation of any tree or graph-based object structure.
2. Structural comparison. [Introspector](https://github.com/francisco-ortin/Introspector) provides an automated method for comparing two (sub)trees within data structures. It also supports tracking changes in a single structure across different execution points by creating deep clones when necessary.
3. Language agnostic. [Introspector](https://github.com/francisco-ortin/Introspector) is independent of specific programming languages. It works with any language compiled for the Java platform, enabling users to inspect how a compiler or interpreter translates language abstractions into Java objects.
4. Report generation. All runtime object structure information can be exported as text or HTML files for further analysis, including searching or processing with other tools. The results of tree comparison can also be generated in text and HTML formats.
5. No source code required. Since [Introspector](https://github.com/francisco-ortin/Introspector) operates at the Java platform level, it does not require access to the application’s source code.
6. Lightweight runtime software visualization. [Introspector](https://github.com/francisco-ortin/Introspector) can be integrated into any Java platform application via its JAR file. Unlike JDPA-based approaches, it does not require running applications in debug mode, preventing significant performance slowdowns.
7. API-based deployment with visual and programmatic support. [Introspector](https://github.com/francisco-ortin/Introspector) is designed as an API that supports both interactive visualization and programmatic usage, making it flexible for diverse types of applications.


## Reference documentation

If you are interested in how [Introspector](https://github.com/francisco-ortin/Introspector) was implemented,
take a look at its architecture[Architecture.md] and the
[JavaDoc](https://francisco-ortin.github.io/Introspector) documentation generated from its source code.

## Keep reading

Next, you can see how to:
* [Install](Installation) [Introspector](https://github.com/francisco-ortin/Introspector).
* [Compile](Compilation) it from its source code.
* [Run](FirstExample) your first example.
* [Generate](ReportGeneration) reports.
* [Compare](CompareObjectStructures) object structures.
* [Use](SourceCodeAndLanguageAgnostic) it in a language-agnostic way and/or without the application's source code.

