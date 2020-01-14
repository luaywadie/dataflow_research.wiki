# Overview of Scanning and Parsing
Scanning and parsing are some of the first steps in the process of compilation.
Scanning refers to assembling tokens from a stream of individual characters,
which is the task undertaken by the scanner/lexer.
The tokens are then fed in to the parser, which looks to match patterns of tokens
against a set of rules called a grammar. These rules define what valid sentences
look like in a language.
*Scanning* is essentially the process of combining a sequence of individual
characters in to the smallest possible units that convey meaning, called
*tokens*. A token in a computer programming language is just like a word in natural
language (e.g., the English language). Again comparing computer language to
natural language, the set of all valid tokens of a computer language are, in
essence, the vocabulary of the language. The set of valid tokens for a computer
language is often called its *lexicon*. The lexicon is defined by a set of rules,
which are typically specified using regular expressions.




**syntax:** Rules defining valid ways symbols may be arranged in a language.
**language:** A set of valid sentences

# Scanning
This is the theory about scanning
## Parsing

# Glossary:
**language:** A set of valid sentences; a set of valid statements, expressions,
etc.
**scanning/lexing:** The process of assembling tokens from a stream of characters.
**token:** The smallest unit in a language which can be used to convey meaning.
**parsing/syntax analysis**: The process of matching sequences of tokens to
rules that specify the form of valid or legal sentences in that language.
**grammar:** A domain specific language that describes a (programming) language
with a set of rules.
**parse tree/concrete syntax tree (CST):** A data structure that shows the rules
that a given input matched, where the internal nodes are rule names, and leaf
nodes are the actual tokens from the input.
**abstract syntax tree (AST):** A data structure which only contains the tokens
from the input which is relevant to the semantics of the input; it is a stripped
down version of the parse tree.
