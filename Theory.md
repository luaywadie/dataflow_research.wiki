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

Most of the information here was obtained from Terrence Parr's book, *Language
Implementation Patterns*, which can be found [here](https://pragprog.com/book/tpdsl/language-implementation-patterns). What is written here is a *very* condensed version of that book, since
the intention here is just a quick reference guide. Reading the book will give a
much more in depth look at the topics.

Although we will not be writing a scanner or parser by hand for this project
(we are using the parser generator tool [ANTLR](https://www.antlr.org/), which
was also built by Terrence Parr), this section will talk a little bit about
implementation patterns for scanners and parsers. This is done both for in the
interest of completeness, but also because an understanding of the internals of
a scanner/parser may help motivate design choices for the lexical and syntactic
specifications.

## Scanning
Scanning is essentially the process of transforming a sequence of characters in
to a sequence of tokens. The rules for forming tokens (called *lexical rules*
or the *lexical specification*) that are part of a language can be thought of
almost like syntax at the character level. A common way of expressing these rules
is to use regular expressions.

Practically, the job of a scanner is to emit tokens for a parser to use. The
scanner will read each character one at a time and see which (if any) of the
lexical rules the input matches. Once it finds a match, it will construct a
Token object. The object will tell what type of token it is (e.g., is it a
number, identifier, etc?), and will hold a string representation of the token,
constructed from the characters that matched the rule.

In an object-oriented context, a scanner can be implemented as a class. For each
type of token (rule), a method will be added to the class which checks to see if
the input follows that rule. If it does, it will construct a Token, which will
likely be used by the parser.

It should be noted that tokens are typically created as needed by the parser,
rather than all at once.

## Parsing
Parsing is similar to scanning, but rather than forming structures from
characters, it forms structures of tokens. The structures formed can be thought
of much like sentences. The combinations of certain types of tokens form these
structures.

As scanning is based on lexical rules, parsing is based on syntactic
rules. Syntactic rules are often specified by a grammar (as is the case for this
project). A grammar specifies the format of valid structures in the language.

Also like a scanner, it can be implemented as a class, where each rule is
expressed as a method of the class. In this project we are using a
recursive-descent parser. This means that each rule method may call other
methods, including itself. This means that a syntax rule may be built out of
a combination of other syntax rules.

With a recursive-descent parser, it is important to make sure to avoid left recursion when defining syntax rules. *Left recursion* occurs when a rule directly calls itself *before* consuming any tokens. This does not mean that a rule may not refer to itself, but it must at least consume 1 token before calling itself. This will otherwise result in an endless call to itself. There are parsers that can handle left recursion, but they won't be discussed here. Though ANTLR will create a top down parser, we can actually write a left recursive grammar. ANTLR will automatically rewrite direct recursive rules for us. They must be directly left recursive (where the rule refers itself directly), as opposed to indirectly left recursive (where rule A immediately refers to rule B which immediately refers back to rule A, before consuming any tokens).

An LL(1) parser is a parser that reads from *L*eft-to-right, and descends in to
rules from *L* left to right, making decisions on which rule to pursue by looking only 1 token ahead. If it were to look ahead 2 tokens, it would be LL(2). In general, if a parser can look *k* tokens ahead to decide which rule to follow, it is considered an LL(*k*) parser. One important point to note is that the *k* value is fixed. Other parsers can use a variable amount of lookahead. In fact, the ANTLR tool uses something called ALL(*), which allows for this. **TODO: This will be discussed later.**

When determining which alternative of a rule to pursue, the parser must decide which rule has potential to match based on the lookahead tokens. For each rule, something called a lookahead set must be computed. A *lookahead set* is simply the set of tokens that can begin a given alternative. The lookahead set is formed by the union of two other sets, called first and follow. *First* is just the set of symbols that can begin the right hand side of a rule. Most of the time this is enough to determine the lookahead set, however if a rule can be matched by the empty token, then we must also use follow to determine the lookahead set. *Follow* is the set of tokens that may follow the empty token when the empty token is matched. A more formal description of the first and follow sets can be found [here](http://www.cs.nuim.ie/~jpower/Courses/Previous/parsing/node48.html).

An LL(*k*) parser is deterministic, meaning that it must be able to differentiate between rules using only the number of tokens that it can look ahead, without backing up and trying a new alternative. This means that the lookahead sets of each rule in a grammar must be disjoint. In an LL(*k*) parser, in order for the lookahead sets to be disjoint between rules, up to the first *k - 1* tokens may match between rules, but the *k*th token must be different. The consequences of this are that having more tokens of lookahead makes for a more powerful parser, because it can recognize a larger set of valid sentences.

Grammars may be contorted to avoid this problem through a strategy called left factorization. *Left factorization* is done by creating a single alternative that begins with the common parts of the rule, then having an alternative between only the parts that differ between the original alternatives.


# Quick Reference Glossary:
**language:** A set of valid sentences; a set of valid statements, expressions,
etc.

**syntax:** Rules defining valid ways symbols may be arranged in a language.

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
