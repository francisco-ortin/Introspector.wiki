# Introspector

[Introspector](https://github.com/francisco-ortin/Introspector) is a general-purpose, 
language-agnostic tool that provides interactive visualization 
of any runtime object data structure on the Java platform. Unlike existing tools, 
Introspector does not require source code access, supports real-time visualization, and enables automated structural 
comparisons of object graphs at different execution points. 
Additionally, it allows for report generation in both text and HTML formats.
Introspector is designed to be lightweight, 
integrating seamlessly into any Java application via its JAR file, 
not requiring entering debug mode with the corresponding runtime performance overhead of other 
JDPA-based approaches. Introspector has been successfully applied in multiple domains, 
including software development, education, and scientific research. 

## Features

These are the main functionalities provided by Introspector:

1. [Runtime visualization of object structures](UsersGuide). By passing the root object, Introspector dynamically visualizes the real-time memory representation of any tree or graph-based object structure.
2. [Structural comparison](CompareObjectStructures). Introspector provides an automated method for comparing two (sub)trees within data structures. It also supports tracking changes in a single structure across different execution points by creating deep clones when necessary.
3. [Language agnostic](SourceCodeandLanguageAgnostic). Introspector is independent of specific programming languages. It works with any language compiled for the Java platform, enabling users to inspect how a compiler or interpreter translates language abstractions into Java objects.
4. [Report generation](ReportGeneration). All runtime object structure information can be exported as text or HTML files for further analysis, including searching or processing with other tools. The results of the tree comparison can also be generated in text and HTML formats.
5. [No source code required](SourceCodeandLanguageAgnostic). Since Introspector operates at the Java platform level, it does not require access to the application’s source code.
6. [Lightweight](Installation#use-jar) runtime software visualization. Introspector can be integrated into any Java platform application via its JAR file. Unlike JDPA-based approaches, it does not require running applications in debug mode, preventing significant performance slowdowns.
7. API-based deployment with [visual](UsersGuide) and [programmatic](ReportGeneration#programmatic) support. Introspector is designed as an API that supports both interactive visualization and programmatic usage, making it flexible for diverse types of applications.


# Reference documentation

If you are interested in how [Introspector](https://github.com/francisco-ortin/Introspector) was implemented,
take a look at its architecture[Architecture](Architecture) and the
[JavaDoc](https://francisco-ortin.github.io/Introspector) documentation generated from its source code.

# Keep reading

Next, you can see how to:
* [Install](Installation) Introspector.
* [Compile](Compilation) it from its source code.
* [Run](FirstExample) your first example.
* [Learn](UsersGuide) how to use the main features of Introspector.
* [See](Examples) some examples of how to use it.
* [Explore](Architecture) its architecture.
* [Generate](ReportGeneration) reports.
* [Compare](CompareObjectStructures) object structures.
* [Use](SourceCodeAndLanguageAgnostic) it in a language-agnostic way and/or without the application's source code.

