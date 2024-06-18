The lexer is responsible for splitting your code into meaningful tokens. This framework offers an extensible lexer that can be easily configured. For simplicity the lexer emits two special tokens to determine the start and the end of the input. The SOF token represents the start of input and EOF the end of the input.

You can initialize the lexer by overriding the InitLexer method:

```csharp
protected override void InitLexer(Lexer lexer)
    {
        lexer.IgnoreWhitespace();
        lexer.Ignore("\r", "\r\n");

        lexer.MatchBoolean(ignoreCasing: true);
        lexer.MatchString("'", "'");
        lexer.MatchNumber(allowHex: true, allowBin: true);

        lexer.Ignore(new SingleLineCommentIgnoreMatcher(PredefinedSymbols.SlashSlash));
        lexer.Ignore(
            new MultiLineCommentIgnoreMatcher(PredefinedSymbols.SlashAsterisk, PredefinedSymbols.AsteriskSlash));
    }
```

The lexer provides several default methods for ignoring characters or matching specific kinds of tokens with various configuration options. Here is a list of all methods:The lexer provides several default methods for ignoring characters or matching specific kinds of tokens with various configuration options. Here is a list of all methods:

|Method|Description|Example|
|------|-----------|-------|
|Ignore|Ignore a character or many characters. You can also specify a predicate.|lexer.Ignore("\r", "\r\n");|
|IgnoreWhitespace|Ignores all kind of whitespaces|lexer.IgnorwWhitespace();|
|AddSymbols|Add keywords to be recognized|lexer.AddSymbols("let", "mut")|

***
Hint: Only symbols that are not recoginition symbols of parselets have to be explicitly added to the lexer.

***

## Building your own matcher to match custom token types

To implement your own token matcher, you need to implement the IMatcher interface with the Match and Build methods. The Match method is responsible for recognizing if this matcher should be executed or not, and the Build method constructs the final token. Below is a simple example of a matcher that recognizes the boolean keywords true and false and builds a token with a boolean type. The implicit cast operator is overloaded on symbol to simply convert strings to symbols. There are also many predefined symbols [here](https://github.com/furesoft/Furesoft.PrattParser/blob/main/Source/Furesoft.PrattParser/PredefinedSymbols.cs)

```csharp
public class BooleanMatcher(bool ignoreCasing = false) : IMatcher
{
    public bool Match(Lexer lexer, char c)
    {
        return lexer.IsMatch("true", ignoreCasing) || lexer.IsMatch("false", ignoreCasing);
    }

    public Token Build(Lexer lexer, ref int index, ref int column, ref int line)
    {
        var oldColumn = column;
        var oldIndex = index;

        if (lexer.IsMatch("true", ignoreCasing))
        {
            lexer.Advance("true".Length);
        }
        else if (lexer.IsMatch("false", ignoreCasing))
        {
            lexer.Advance("false".Length);
        }

        return new(PredefinedSymbols.Boolean, lexer.Document.Source[oldIndex..index], line, oldColumn);
    }
}
```

## Usage of IgnoreMatcher
### Predefined
To ignore comments you can use one of the predefined IgnoreMatchers. The `MultiLineCommentIgnoreMatcher` can ignore characters in multible lines and the `SingleLineCommentIgnoreMatcher` ignores comments for a single line. The SingleLineCommentIgnoreMatcher is a special configured MultilineCommentIgnoreMatcher that matches only until the line end.

### Building your own custom IgnoreMatcher
An IgnoreMatcher is responsible for advancing the cursor in the lexer based on certain conditions. You can build your own by implementing the `IIgnoreMatcher` interface.

