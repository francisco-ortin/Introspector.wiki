# Language and source-code agnostic

Introspector uses reflection at the Java platform level, not at the programming language level. 
This provides two main benefits:

1. It can be used with any language that runs on the Java Virtual Machine (JVM), such as Java, Scala, Kotlin, Groovy, or Clojure.
2. Introspector does not need the source code of the program to be analyzed. It only needs the compiled `.class` files of the program or a `.jar` file containing them.

## Example in Kotlin

The following example shows a simple Kotlin API to parse arithmetic expressions and build an Abstract Syntax Tree (AST)
representing that expression. The main function in the API is `parseArithmeticExpression`,
which receives a string with the expression and returns an `Expression` object representing the AST.

Its source code is included in the `ExpressionParser.kt` file of the `examples.kotlin` package
included in the repository:


```kotlin
package examples.kotlin;

// Public API function
fun parseArithmeticExpression(expression: String): Expression {
    return Parser(expression).parse()
}

sealed class Expression {
    data class Number(val value: Double) : Expression()
    data class ArithmeticExpression(val left: Expression, val operator: Operator, val right: Expression) : Expression()
    data class UnaryMinus(val operator: Operator, val expr: Expression) : Expression()
    
    enum class Operator(val symbol: String, val precedence: Int) {
        PLUS("+", 1),
        MINUS("-", 1),
        TIMES("*", 2),
        DIV("/", 2),
        POW("^", 3),
        UNARY_MINUS("-", 4);
        
        companion object {
            fun fromSymbol(symbol: String): Operator? = values().find { it.symbol == symbol }
        }
    }
}

class Parser(private val input: String) {
    private var pos = 0
    
    fun parse(): Expression {
        val expr = parseExpression()
        if (pos < input.length) {
            throw IllegalArgumentException("Unexpected character '${input[pos]}' at position $pos")
        }
        return expr
    }
    
    private fun parseExpression(): Expression = parseBinaryOp(0)
    
    private fun parseBinaryOp(minPrecedence: Int): Expression {
        var left = parseUnaryOp()
        
        while (true) {
            val op = peekOperator() ?: break
            if (op.precedence < minPrecedence) break
            
            // Consume the operator
            pos += op.symbol.length
            skipWhitespace()
            
            // Special handling for right-associative operators (like ^)
            val right = if (op == Expression.Operator.POW) {
                parseBinaryOp(op.precedence)
            } else {
                parseBinaryOp(op.precedence + 1)
            }
            
            left = Expression.ArithmeticExpression(left, op, right)
        }
        
        return left
    }
    
    private fun parseUnaryOp(): Expression {
        skipWhitespace()
        
        val op = peekOperator()
        if (op == Expression.Operator.MINUS) {
            pos += op.symbol.length
            skipWhitespace()
            val expr = parseUnaryOp()
            return Expression.UnaryMinus(Expression.Operator.UNARY_MINUS, expr)
        }
        
        return parsePrimary()
    }
    
    private fun parsePrimary(): Expression {
        skipWhitespace()
        
        when {
            peek() == '(' -> {
                pos++ // consume '('
                val expr = parseExpression()
                skipWhitespace()
                if (peek() != ')') {
                    throw IllegalArgumentException("Expected ')' at position $pos")
                }
                pos++ // consume ')'
                return expr
            }
            peek().isDigit() -> {
                return parseNumber()
            }
            else -> {
                throw IllegalArgumentException("Unexpected character '${peek()}' at position $pos")
            }
        }
    }
    
    private fun parseNumber(): Expression.Number {
        val start = pos
        while (pos < input.length && (input[pos].isDigit() || input[pos] == '.')) {
            pos++
        }
        val numberStr = input.substring(start, pos)
        return Expression.Number(numberStr.toDouble())
    }
    
    private fun peekOperator(): Expression.Operator? {
        skipWhitespace()
        for (op in Expression.Operator.values()) {
            if (input.startsWith(op.symbol, pos)) {
                return op
            }
        }
        return null
    }
    
    private fun peek(): Char = if (pos < input.length) input[pos] else '\u0000'
    
    private fun skipWhitespace() {
        while (pos < input.length && input[pos].isWhitespace()) {
            pos++
        }
    }
}
```

## Generating a JAR file

The previous Kotlin parser can be compiled and packaged into a JAR file.
Make sure you have the [Kotlin compiler installed](https://kotlinlang.org/docs/command-line.html) and available in your PATH.
Then, run the following command in the directory where the `ExpressionParser.kt` file is located:

```bash
kotlinc ExpressionParser.kt -include-runtime -d expression-parser.jar
```

The `-include-runtime` option bundles the Kotlin runtime into the `expression-parser.jar` JAR, making it self-contained.


## Using the JAR file

To make Introspector visualize the AST generated by the Kotlin parser in the JAR file,
you just need to create a program that parses an arithmetic expression and
passes the resulting AST to Introspector. Again, you can use any JVM language.
We will use Java for this example (`KotlinASTExample.java` file in the `examples.kotlin` package):

```Java
package examples.kotlin;

import introspector.model.IntrospectorModel;
import introspector.view.IntrospectorView;

public class KotlinASTExample {
    public static void main(String[] args) {
        Expression ast = ExpressionParserKt.parseArithmeticExpression("1.1 + 2.2 * -3");
        IntrospectorModel model = new IntrospectorModel("Arithmetic expression", ast);
        new IntrospectorView("AST", model);
    }
}
```

Now, place in the same directory the following files:
1. `expression-parser.jar` (the JAR file generated in the previous step with the Kotlin parser).
2. `introspector-<version>.jar` (the binary JAR file of Introspector).
3. The previous `KotlinASTExample.java` source file.

Notice that you do not need to include the Kotlin source code (i.e., `ExpressionParser.kt`) in the same directory.

Then, compile the Java program using the following command (use `:` in Linux and macOS, and `;` in Windows):

```bash
javac -cp expression-parser.jar:introspector-1.3.1.jar:. KotlinASTExample.java -d .
```

This command compiles the `KotlinASTExample.java` file and generates a `KotlinASTExample.class` binary file in the 
`examples/kotlin` subdirectory.

## Visualizing the object structure from Java, calling the Kotlin parser without accessing its source code

Finally, you can visualize the AST object structure for the `1.1+2.2*-3` expression by running 
the Java program in the following way (recall using `;` in Windows):

```bash
java -cp expression-parser.jar:introspector-1.3.1.jar:. examples.kotlin.KotlinASTExample
```

Introspector is shown, visualizing the object structure of the AST generated in Kotlin, 
without accessing its source code:


![Kotlin AST](imgs/example-kotlin.png)

Notice that, in the previous execution, the source code of neither the Kotlin parser nor 
the Java application was used by Introspector. 
This is a benefit of using reflection at the Java platform level.

