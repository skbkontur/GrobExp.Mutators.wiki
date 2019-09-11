### Getting started

Suppose we need to convert the class `Source` to the class `Dest`.

```csharp
public class Source
{
    public string Email { get; set; }

    public string UserId { get; set; }

    public Tuple<string, string>[] Properties { get; set; }
}

public class Dest
{
    public string Login { get; set; }

    public Guid UserId { get; set; }

    public KeyValuePair<string, string>[] Properties { get; set; }
}
```

We should create a class derived from the abstract class `ConverterCollection<TSource, TDest>`, which exposes a public method `GetConverter` that returns `Func<TSource, TDest>` – desired conversion function.
Then we are expected to provide implementation for abstract method `Configure`.
This method should contain conversion rules, which could be set using `configurator` parameter.

```csharp
public class ExampleConverterCollection : ConverterCollection<Source, Dest>
{
    public UserConverterCollection(IPathFormatterCollection pathFormatterCollection, 
                                   IStringConverter stringConverter)
        : base(pathFormatterCollection, stringConverter)
    {
    }

    protected override void Configure(MutatorsContext context, 
                                      ConverterConfigurator<Source, Dest> configurator)
    {
        configurator.Target(dest => dest.Login)
                    .Set(source => source.Email);

        configurator.Target(dest => dest.UserId)
                    .Set(source => Guid.Parse(source.UserId));

        configurator.Target(dest => dest.Properties.Each().Key)
                    .Set(source => source.Properties.Current().Item1);
        configurator.Target(dest => dest.Properties.Each().Value)
                    .Set(source => source.Properties.Current().Item2);
    }
}
```

We use configurator's method `Target` to provide a path to a property, to which we want to set a value.
Method `Set` is used to provide a function returning a value to set.
`Target` method takes as a parameter a lambda expression with single argument of type `Dest`, while `Set` method takes lambda expression with a parameter of type `Source`.
Note that `Target` must be called before `Set` method.

### `If` method

Conversion rule can depend on some condition involving some `TSource` properties. Mutators allow to define such conversions with `If` method:

```csharp
configurator.If(source => source.IsLegalEntity)
            .Target(dest => dest.TaxNumber)
            .Set(source => source.LegalEntityInfo.Inn);

configurator.If(source => !source.IsLegalEntity)
            .Target(dest => dest.TaxNumber)
            .Set(source => source.IndividualEntrepreneurInfo.Inn);
```

`If` method takes lambda expression which must return `bool?`.
Method returns new `ConverterConfigurator` instance that contains information about applied condition.
All conversions created using this instance will happen if condition is satisfied.
If `If` method is applied multiple times, conversion will happen if all conditions passed to `If` methods are satisfied.

### `Goto` method

`Goto` is a method which helps to get rid of boilerplate code. Instead of writing long and slightly different paths, you can travel to some node of document tree and define conversion rules for subtree of this node.

```csharp
var valuesConfigurator = configurator.GoTo(dest => dest.Values.Each(), 
                                           source => source.Values.Current());
valuesConfigurator.Target(dest => dest.Key)
                  .Set(source => source.Item1);
valuesConfigurator.Target(dest => dest.Key)
                  .Set(source => source.Item2);
```

`Goto` method returns new `ConverterConfigurator` instance, which "remembered" a path to some node of document tree. All configurator methods called on new instance will take as parameters paths going from corresponding document subtree root. Example above shows how `Properties` conversion can be rewritten using `Goto` method.

### Other methods

`ConverterConfigurator` also has some handy overloads for `Set` method alongside with other useful methods in [ConverterConfiguratorExtensions](https://github.com/skbkontur/GrobExp.Mutators/blob/master/Mutators/ConverterConfiguratorExtensions.cs).

### ConverterCollection constructor parameters.

#### PathFormatterCollection parameter

`PathFormatterCollection` parameter is irrelevant in context of a simple document conversion, so you can simply pass `new PathFormatterCollection` as the constructor parameter. It's used when some field or property you convert requires preliminary validation (see [TODO: link to validation before conversion]).

#### StringConverter parameter

`StringConverter` parameter is used only for custom fields conversion, so if you don't use custom fields, you can simply pass null to the corresponding constructor parameter.

### MutatorsContext

`MutatorsContext` is a parameter of the `Configure` method, which is used to customize a conversion ruleset.
By passing diferent contexts in `GetConverter` method you can get different conversion functions. 
If you don't use `context` parameter, you can simply pass `MutatorsContext.Empty` to `GetConverter` method. 

If you intend to customize conversion rules, you should create a class deriving from the `MutatorsContext` class and implement the `GetKey` method, which should return different strings for different contexts.
You can see usages of [TestConverterContext](https://github.com/skbkontur/GrobExp.Mutators/blob/master/Mutators.Tests/FunctionalTests/TestConverterContext.cs) as an example of this feature.

Note that compiling conversion function can take a long time, so the result of a compilation for each different `MutatorsContext` is cached inside a `ConverterCollection` instance.
All consequent calls of the `GetConverter` method on this instance with the same `context` parameter will return the cached conversion function.

### More examples

You can find more conversion examples in [converter collections](https://github.com/skbkontur/GrobExp.Mutators/tree/master/Mutators.Tests/FunctionalTests/ConverterCollections) in functional tests.

