# Installation

To use the Furesoft PrattParser framework, you can install it via NuGet:

```sh
dotnet add package Furesoft.PrattParser
```

# Preparation
1. Create a new class that holds all your components and inherit from Furesoft.PrattParser.Parser
2. Implement the necessary methods (InitLexer, InitParselets)
3. Init the [Lexer](https://github.com/furesoft/Furesoft.PrattParser/wiki/The-Lexer)
4. Add your [parselets](https://github.com/furesoft/Furesoft.PrattParser/wiki/Configuring-The-Parser)
5. Done

You can find an example that uses all approaches [here](https://github.com/furesoft/Furesoft.PrattParser/blob/main/Source/TestProject/TestParser.cs)
