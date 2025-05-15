# Download binaries

The fastest way to install Introspector is to download its binary `.jar` distribution file.

1. Go to the [Instrospector website](https://github.com/francisco-ortin/introspector).
2. Click on the *Releases* link on the right side of the page.
3. Download the last `.jar` file from the *Assets* section.
4. (Optionally) Add the `.jar` file to your classpath.

<a id="use-jar"></a>
# Use the JAR file

Then you can create your [first example](FirstExample) application using Introspector in 
[any application compiled for the Java platform](SourceCodeAndLanguageAgnostic).
That is, you can use any JVM-compiled such as Java, Scala, Kotlin, Groovy, or Clojure.

For example, if you want to compile a `Hello.java` that uses Introspector, you can do it as follows  from the command line prompt:

```bash
javac -cp <path_to_introspector_jar> Hello.java
```

where `<path_to_introspector_jar>` is the path to the `.jar` file you downloaded in the previous step.
If you have added the introspector `.jar` file to your classpath, you can omit the `-cp` option.

Then, you can run your application as follows:

```bash
java -cp <path_to_introspector_jar>:<path_to_your_application> Hello
```
where `<path_to_your_application>` is the path to your application (use `:` in Linux and macOS, and `;` in Windows).

# Compiling the source code

If you are interested in compiling the source code of Introspector, you can do it as explained [here](Compilation).
