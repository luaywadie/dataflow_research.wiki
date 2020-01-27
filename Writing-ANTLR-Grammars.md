# Writing Grammar Files
- File must begin with: *grammar <GrammarName>;*

- Parser rules begin with lowercase letters, and by convention, all letters should be lowercase

- Lexer rules being with uppercase letters, and by convention, all letters should be uppercase

  - specify lexer rules with regular-expression-like syntax, e.g:

    - * means 0 or more

    - + means 1 or more

    - [a-zA-Z] means any single letter

    - [0-9] means any single digit

    - can combine these (e.g. [0-9]+ means 1 or more digits)

- Alternatives within a rule are separated by |

  - Alternatives can be given name by placing *# <Name>* after the alternative and before the ending *;* or the alternative separator

  - Either all or none of the alternatives must be named for a rule

  - Produces one visitor method per named alternative, rather than a method for the rule name itself

- Subrules (portions of rules) are grouped with ()

- *Left recursive* rules have at least 1 alternative which self references that rule before referencing another; see more about this [here](https://github.com/luaywadie/dataflow_research/wiki/Compiler-Front-End)

  - ANTLR rewrites these direct left recursive rules for you, but can't for indirect left recursion

- Grammars may be split in to separate lexer and parser grammar files

  - Lexer grammar file will need to begin with: *lexer grammar <LexerGrammarName>* to differentiate from parser grammar
  
  - Import lexer grammar in the parser grammar with: *import <LexerGrammarName>*
