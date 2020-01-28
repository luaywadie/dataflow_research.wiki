# Installing ANTLR4
Instructions [here](https://github.com/antlr/antlr4/blob/master/doc/getting-started.md)

# Running the Tool From the Command Line
- Command line options can be found [here](https://github.com/antlr/antlr4/blob/master/doc/tool-options.md)

- If using IntelliJ IDEA, there is a [plugin](https://github.com/antlr/intellij-plugin-v4/blob/master/README.md) available for ANTLR4

1. cd into the directory that the grammar file is in

2. Run the parser generator with: antlr4 \<GrammarName\>.g4 \[options\]

3. Compile the generated classes: javac *.java

4. Test the generated parser: grun <GrammarName> <rule to start parsing with> [options]

5. Integrate in to program

* Integrating In To Program
```java
import org.antlr.v4.runtime.*;
import org.antlr.v4.runtime.tree.*;
import org.antlr.v4.runtime.BufferedTokenStream;
import org.antlr.v4.runtime.CharStream;
import org.antlr.v4.runtime.CharStreams;

// can read from file, stream, reader, etc. (see the class for all options)
CharStream stream = CharStreams.fromFileName(fileName);
<GrammarName>Lexer lexer = new <GrammarName>Lexer(stream);
// provides tokens to parser
BufferedTokenStream tokenStream = new BufferedTokenStream(lexer);
<GrammarName>Parser parser = new <GrammarName>Parser(tokenStream);
// get the root CST node
// if you want to start at some other rule for some reason, replace root() with that rule's method
ArithmeticParserParser.RootContext cstRoot = parser.root();

//... do whatever you want with the parse tree (from the root)
```
