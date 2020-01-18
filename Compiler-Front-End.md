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
- Compiler front-end refers to the scanner and parser

- Scanner creates tokens, which are used by the parser

- The output of the front end is an *abstract syntax tree (AST)*

- For this project we are not writing the front end by hand, but instead by a parser generator called **ANTLR4**

- Performs lexical and syntactic analysis (whereas backend handles semantic analysis, optimization, and code generation)

## Scanning
- Scanning transforms a sequence of characters into tokens

- Tokens are like words in natural language

- Lexical specification tells us what the different types of words are, and the form they can take

- E.g., we can specify identifier tokens informally like this: `ID : letter (letter or number)*`

- Emits tokens to be consumed by the parser

- Created tokens contain information about the type of token it is (ID, number, etc.), and the string that forms the token

- Scanner can be implemented as class with methods for each lexical rule

## Parsing
- Analyzes structure of a program (syntactic analysis) from tokens

- Creates intermediate representation of the program (called concrete syntax tree (CST), or parse tree)

... - Interior nodes are the rule names

... - Leaf nodes are the tokens

... - Not used directly by back end, first converted to AST

- Abstract syntax tree (AST) is a stripped down version of the CST that only holds information relevant to the semantics of the program
... - Used by back end

- Syntactic structure defined by grammar rules

- Can be implemented as class, with methods for each rule in the grammar

- This project will use a *recursive-descent* parser generated by the ANTLR parser generator

### Left Recursion
- *Left recursion* must be avoided in recursive-descent parsers

... - Occurs when a rule references itself before it can consume any tokens

- ANTLR can handle direct left recursive grammars, but not *indirect left-recursive* ones (more about this in the sections on ANTLR)

### LL Parser
- Reads *l*eft to right, creates parse tree from *l*eftmost derivation

- A form of recursive-descent parser

- LL(1) parser uses 1 *lookahead token*, LL(2) uses 2, LL(*k*) uses K, etc.

- ANTLR generates parsers with adaptive amounts of lookahead (more on this in the sections about ANTLR)

### Lookahead Sets and Determinism
- Parser makes decision about which rule to follow based on lookahead token(s)

- Lookahead set is the set of tokens that may begin an *alternative* of a rule

... - Formed by union of *first* and *follow sets* (see glossary)

... - More about first and follow sets [here](http://www.cs.nuim.ie/~jpower/Courses/Previous/parsing/node48.html)

- LL parsers only work when lookahead sets of alternatives are disjoint (*deterministic*)

- *Nondeterministic* grammars can be rewritten using [*left factorization*](https://stackoverflow.com/questions/15194142/difference-between-left-factoring-and-left-recursion)
