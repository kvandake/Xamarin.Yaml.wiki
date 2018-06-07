```cs
var parserConfig = new ParserConfig
{
  Separator = ".",
  ThrowWhenKeyNotFound = true
};

var yamlContent = "...";
var parser = new Parser(parserConfig, yamlContent);

var value = parser.FindValue("key");
var allValues = parser.Dump();
```