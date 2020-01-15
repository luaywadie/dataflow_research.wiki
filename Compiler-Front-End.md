# Compiler Front End Quick Reference Glossary:
**compiler front-end:** The scanner and parser; performs lexical and syntactic analysis (*not* semantic analysis).

**scanning/lexing:** The process of assembling tokens from a stream of characters.

**parsing/syntactic analysis:** The process of checking whether given inputs are valid in a given language; outputs a parse tree.

**lexical specification:** The rules used to form valid tokens for a given language; used by a parser generator to generate a scanner.

**scanner:** Software that reads input characters and constructs tokens.

**parser:** Software that creates a parse tree for some input.

**parser generator:** A tool that takes a lexical specification and grammar specification and generates the scanner and parser.

**token:** The smallest unit in a language which can be used to convey meaning.

**language:** A set of valid sentences; a set of valid statements, expressions, etc.

**syntax:** Valid ways symbols may be arranged in a language.

**grammar:** A domain specific language for made up of rules specifying the syntax of a language; used by parser generators to generate the parser.

**rule:** A part of a grammar (or lexical specification) that defines one form of legal input for a language; is made up of a non-terminal and RHS; is translated in to a function in the parser (or lexer).

**nonterminal:** A symbol used in a grammar which represents some pattern to be matched; is defined by its right hand side (RHS).

**terminal:** An atomic unit used for derivation of nonterminals; token.

**right hand side (RHS):** (of a grammar rule), a combination of terminals and nonterminals that may be used to derive a rule; there may be more than 1 alternative for any given nonterminal.

**alternative**: (of a RHS), different forms that are considered as valid derivations of some nonterminal.

**top-down parser:** A parser which builds a parse tree from the root to leaves (as opposed to leaves to root); internal nodes of the constructed tree are the rules, and the leaves are the actual tokens used to match the rule.

**recursive-descent parser:** A top-down parser which uses functions to match syntax rules, where the rules may recursively reference themselves.

**left-recursion:** When a parsing function references, and therefore calls itself before consuming any tokens.

**direct left recursion:** Left recursion resulting from a rule calling itself from itself (as opposed to from another function).

**indirect left recursion:** Left recursion resulting from a call to another rule, which immediately calls the original rule.

**LL(1) parser:** A form of recursive-descent parser which reads input from left to right, and performs leftmost derivation of the parse tree.

**leftmost derivation:** When a rules are matched from left to right when creating a parse tree.

**LL(*k*):** A form of recursive-descent parser with *k* tokens of lookahead.

**lookahead:** How many tokens a parser may look ahead to match rules.

**lookahead set:** The set of tokens that an alternative may begin with; made up of first and follow sets.

**first set:** The set first tokens that could be the first thing matched when applying an alternative.

**follow set:**: The first token that may follow the empty token in the application of a rule.

**deterministic parser:** A parser that makes only one decision on which alternative to attempt to match; does not back up upon failing to match the chosen alternative.

**non-deterministic (backtracking) parser:** A parser which, upon failing to match with one alternative of a rule, can back up to try and match a different alternative.

**left factorization:** The process of converting a nondeterministic grammar to a deterministic one by combining multiple alternatives resulting in non-determinism in to a single alternative where the common starting tokens still appear at the beginning, but the rest of the different rules are expressed as nested alternatives.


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

# Compiler Front End
The front-end of a compiler is the scanner and parser. The scanner creates tokens, which are used by the parser to make sure that a program is valid in a given language. The output of the front end is an *abstract syntax tree (AST)*, which is used by the back end.

Most of the information here was obtained from Terrence Parr's book, *Language Implementation Patterns*, which can be found [here](https://pragprog.com/book/tpdsl/language-implementation-patterns). What is written here is a *very* condensed version of the first 4 chapters of that book, since the intention here is just a quick reference guide, not a full discussion of the topics. Reading the book will give a much more in depth look at the topics, with examples.

Although we will not be writing a scanner or parser by hand for this project (we are using the *parser generator* tool [ANTLR](https://www.antlr.org/), which was also built by Terrence Parr), this section will talk a little bit about implementation patterns for scanners and parsers. This is done both for in the interest of completeness, but also because an understanding of the internals of a scanner/parser may help motivate design choices for the lexical and syntactic specifications.

## Scanning
*Scanning* is essentially the process of transforming a sequence of characters in to a sequence of tokens. *Tokens* are the most basic units used to convey meaning in a program. The rules for forming tokens (called *lexical rules* or the *lexical specification*) that are part of a language can be thought of almost like syntax at the character level. A common way of expressing these rules is to use regular expressions.

For example, we can specify identifier tokens in the following (informal) way:
  `ID : letter (letter or number)*`

Practically, the job of a scanner is to emit tokens for a parser to use. The scanner will read each character one at a time and see which (if any) of the lexical rules the input matches. Once it finds a match, it will construct a token object. The object will tell what type of token it is (e.g., is it a number, identifier, etc?), and will hold a string representation of the token, constructed from the characters that matched the rule.

In an object-oriented context, a scanner can be implemented as a class. For each type of token (rule), a method will be added to the class which checks to see if the input follows that rule. If it does, it will construct a token.

It should be noted that tokens are typically created as needed by the parser, rather than all at once.

## Parsing
Parsing is similar to scanning, but rather than forming structures from characters, it forms structures from whole tokens. The structures formed can be thought of much like sentences. The output of the parse operation is an intermediate representation of the program, which is easier to work with than raw text. This output is a tree data structure, and can be either a concrete syntax tree (CST) or abstract syntax tree (AST). See the book mentioned above, `Language Implementation Patterns` for more information, as well as examples.

As scanning is based on lexical rules, parsing is based on syntactic rules. Syntactic rules are often specified by a grammar (as is the case for this project). A *grammar*  specifies the format of valid structures in the language.

### Implementation
Also like a scanner, it can be implemented as a class, where each rule is expressed as a method of the class. In this project we are using a *recursive-descent parser*. This means that each rule method may call other methods, including itself. This means that a syntax rule may be built out of a combination of other syntax rules.

### Left Recursion
With a recursive-descent parser, it is important to make sure to avoid left recursion when defining syntax rules. *Left recursion* occurs when a rule directly calls itself before consuming any tokens. This does not mean that a rule may not refer to itself, but it must at least consume 1 token before calling itself. This will otherwise result in an endless call to itself. There are parsers that can handle left recursion, but they won't be discussed here. Though ANTLR will create a top down parser, we can actually write a left recursive grammar. ANTLR will automatically rewrite directly left-recursive rules for us. They must be *directly left recursive* (where the rule refers itself directly), as opposed to *indirectly left recursive* (where rule A immediately refers to rule B which immediately refers back to rule A, before consuming any tokens).

### LL Parser
An *LL(1)* parser is a parser that reads from *L*eft-to-right, and descends in to rules from *L* left to right, making decisions on which rule to pursue by looking only 1 token ahead. If it were to look ahead 2 tokens, it would be LL(2). In general, if a parser can look *k* tokens ahead to decide which rule to follow, it is considered an LL(*k*) parser. One important point to note is that the *k* value is fixed. Other parsers can use a variable amount of lookahead. In fact, the ANTLR tool uses something called ALL(*), which allows for this. **TODO: This will be discussed later.**

### Lookahead Sets and Determinism
When determining which alternative of a rule to pursue, the parser must decide which rule has potential to match based on the lookahead tokens. For each rule, something called a lookahead set must be computed. A *lookahead set* is simply the set of tokens that can begin a given alternative. The lookahead set is formed by the union of two other sets, called first and follow. *First* is just the set of symbols that can begin the right hand side of a rule. Most of the time this is enough to determine the lookahead set, however if a rule can be matched by the empty token, then we must also use follow to determine the lookahead set. *Follow* is the set of tokens that may follow the empty token when the empty token is matched. A more formal description of the first and follow sets can be found [here](http://www.cs.nuim.ie/~jpower/Courses/Previous/parsing/node48.html).

LL parsers only work when the lookahead sets of rule alternatives are disjoint (meaning the lookahead sets have nothing in common). Parsing decisions are considered deterministic in this case that the lookahead sets are disjoint, because the parser can make a decision on which alternative to follow given the amount of lookahead it has. *Deterministic parsers* make one definite decision on which alternative to follow. Once a parser decided to follow an alternative, it continues until all tokens and nonterminals have been matched, or an error occurs. It may not go back and try to match a different alternative. Contrary to this, a *non-deterministic parser*, also know as a *backtracking parser*, backs to attempt matching a different alternative if it fails to match a given alternative. We are not using a backtracking parser, so there will be no more details given of them here.

In the case that a rule has been written in a nondeterministic manner, the problem can be remedied by rewriting the rule using *left factorization*. This works similarly to factorization in math. If you have multiple productions that have the same lookahead set, you start by combining them in to to a single rule where you have factored out the common tokens. Once you have placed these common tokens at the beginning (factored them), you list alternatives to follow for the rest of the rule.

One consequence of having a deterministic parser is that having more tokens of lookahead increases the power of the parser. That is, with more tokens of lookahead, a parser can recognize a larger set of languages. With enough lookahead, the contortion of grammar by left factorization can be avoided.

The book *Language Implementation Patterns* has a great explanation of lookahead sets, as well as left factorization.
