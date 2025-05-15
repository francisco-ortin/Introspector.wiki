# Compilation of Introspector

You can compile Introspector using either Maven or the Java compiler. 
First, you need to download its source code.

## Download the source code

To download the source code, you can either clone the [GitHub repository](https://github.com/francisco-ortin/Introspector) or download it as a zip file.

### Clone the repository

To clone the repository, you need to have [git](https://git-scm.com/downloads) installed on your machine.
Then use the following command from the command line prompt:

```bash
git clone https://github.com/francisco-ortin/Introspector.git
```
This will create a local copy of the repository on your machine in the `Introspector` directory.

### Download the zip file

Go to the [GitHub repository](https://github.com/francisco-ortin/Introspector), click on the green **Code** button, and select **Download ZIP**.
This will download a zip file containing the source code. Uncompress the zip file to extract the source code into an `Introspector` directory.

## Compiling the source code

### Using Maven

To compile Introspector using Maven, you need to have [Maven](https://maven.apache.org/download.cgi) 
installed on your machine. Make sure you have Maven included in your PATH environment variable.
Then, navigate to the `Introspector` directory and run the following command:

```bash
mvn clean install
```

This will compile the source code, run the tests, and package the application into an `introspector-<version-number>.jar` file.

### Using the Java compiler

Make sure you have the [Java Development Kit](https://www.oracle.com/java/technologies/downloads/) 
(JDK) installed on your machine 
and that the `javac` command is available in your PATH environment variable.

Then, compile the sources by:

1. Copy the contents of `src/main/resources` folder into `src/main/java`.
2. Go to the `src/main/java` directory and compile Introspector by:

``` Bash
    javac introspector/*.java
    javac examples/*.java
``` 

This will compile all the Java files in the `introspector` and `examples` directories,
generating the corresponding `.class` files.

If you want to generate a JAR file, you can use the following command:

```bash
    jar cvf introspector.jar introspector/*.class examples/*.class
```

This will create an `introspector.jar` file containing all the compiled classes.

# First example

Now that you have the Instropector binaries, you can run your [first example](FirstExample).

