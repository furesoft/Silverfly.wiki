Furesoft.PrattParser has a seperate package to help you to test your parser. 

You can add the `Furesoft.PrattParser.Testing` nuget package to your test project. 
To define tests you have to implement the `SnapshotParserTestBase` class. 
To make your life easier the package uses snapshot testing. Instead of checking every single property and subproperties by your own the verifier checks the hole object graph by asking you if it's correct by presenting you the json of the object. To verify if tests are failed or success you can use [this](https://github.com/VerifyTests/Verify.Terminal) tool.

A sample test instance can be found [here](https://github.com/furesoft/Furesoft.PrattParser/blob/main/Source/TestProject/Tests.cs)