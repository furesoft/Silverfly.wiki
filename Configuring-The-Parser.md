# Parselets

Parselets are small components that represents and builds special kind of syntax parts (e.g. Assignments, Function Calls, Class Declarations).

You can use predefined parselets to parse prefix/postfix, binary and ternary operators. You can specifiy the binding power (how strong will be the operator applied) and associativity (left->right or right->left).

To attach parselets to your parser you can use helper methods.

If a parselt is already registered it will replaced by the new parselet.

```csharp
protected override void InitParselets()
    {
        Register(PredefinedSymbols.Name, new NameParselet());

        Register("(", new CallParselet(BindingPowers.Get("Call").Id));

        Ternary("?", ":", "Conditional");

        AddArithmeticOperators();
        AddBitOperators();
        AddLogicalOperators();
        AddCommonLiterals();
        AddCommonAssignmentOperators();

        Prefix("not");
        Postfix("!");

        InfixRight("^", "Exponent");

        InfixLeft("->", "Product");

        Block(PredefinedSymbols.SOF, PredefinedSymbols.EOF,
            seperator: PredefinedSymbols.Semicolon);
    }
```

The sample above uses several different helper methods. A `Block` parses a list of expressions.

## Parsing

When your parser is composed together you can use it to parse strings by calling the static Parse method with your defined parser class.

`Parser.Parse<TestParser>(input)`

you can optionally give a filename and which kind of node is parsed at top level: expressions or statements