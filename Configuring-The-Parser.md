# Parselets

Parselets are small components that represents and builds special kind of syntax parts (e.g. Assignments, Function Calls, Class Declarations).

You can use predefined parselets to parse prefix/postfix, binary and ternary operators. You can specifiy the binding power (how strong will be the operator applied) and associativity (left->right or right->left).

To attach parselets to your parser you can use helper methods.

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

        Operator("not" + expr());
        Operator(expr() + "!");

        InfixRight("^", "Exponent");

        InfixLeft("->", "Product");

        Block(PredefinedSymbols.SOF, PredefinedSymbols.EOF,
            seperator: PredefinedSymbols.Semicolon);

        StmtBuilder<IfNode>(
            "if" + expr("Cond") + "then" +
                expr("Body") +
            "else" +
                expr("ElseBody"));

        ExprBuilder<IfNode>(
            (keyword("ifnt") | "unless") + expr("Cond") + "then" +
                expr("Body")
        );
    }
```

The sample above uses several different helper methods. A `Block` parses a list of expressions.
The Helper methods `Operator`, `StmtBuilder` and `ExprBuilder` are used to directly express the syntax of your component without the need of implementing a hole class. If your ast node has only the standard empty construcktor the syntax elements have to be named like your properties to initialize those. If you have a custom constructor the syntax elements don't have to be named and the constructor will be called with all parsed syntax elements.

***
You can also save tokens to your ast node in dynamic parselets by giving the keyword a name with the `keyword` method.
***

The `Operator` helper scans your order of elements and then register the right operator kind.

Sample:
- `Operator("!" + expr());` registers a prefix operator
- `Operator(expr() + "++");` registers a postfix operator

Currently the Operator helper method cannot register binary operators. But it is planned in future versions.

## Parsing

When your parser is composed together you can use it to parse strings by calling the static Parse method with your defined parser class.

`Parser.Parse<TestParser>(input)`

you can optionally give a filename and which kind of node is parsed at top level: expressions or statements