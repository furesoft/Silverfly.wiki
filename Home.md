Furesoft.Pratt Parser is a framework to build parsers with ease. It has reusable components that can be sticked together to build new parsers.

# Definitions:
## Parselet
A parselet is a tiny components that has the responsibility to parse a certain kind of syntax construct (e.g. a variable declaration)

## Matcher
A matcher is used to tell the lexer how to build lexemes like numbers, strings, keywords

## IgnoreMatcher
An ignore matcher tells the lexer to ignore charackters. If you have a language that don't rely on whitespaces you can ignore them or you can use an ignore matcher to allow comments in the code.

The parser is glued by all of the above components and it has some helper methods to make it easier to glue them together.
