## Getting started

The Mutators library provides a way to define document validations.
By a document we mean a C# class with some fileds and/or properties that in turn can be classes, structures, arrays or basic C# language types.
For example:

```csharp
public class UserData
{
    public string UserId { get; set; }

    public ContactInfo ContactInfo { get; set; }

    public string[] UserGroupIds { get; set; }
}

public class ContactInfo
{
    public string Email { get; set; }

    public string Phone { get; set; }
}
```

In order to use Mutators validation mechanics we should create a class derived from the abstract class `DataConfiguratorCollectionBase<TData>` with the `UserData` class as it's generic type parameter.
Then we should provide an implementation for the abstract method `Configure`.
In this method you can set validation rules using the `MutatorsConfigurator` parameter.

```csharp
public class UserDataConfiguratorCollection : DataConfiguratorCollectionBase<UserData>
{
    public UserDataConfiguratorCollection(IDataConfiguratorCollectionFactory dataConfiguratorCollectionFactory,
                                          IConverterCollectionFactory converterCollectionFactory,
                                          IPathFormatterCollection pathFormatterCollection)
        : base(dataConfiguratorCollectionFactory, converterCollectionFactory, pathFormatterCollection)
    {
    }

    protected override void Configure(MutatorsContext context, MutatorsConfigurator<UserData> configurator)
    {
        configurator.Target(x => x.UserId)
                    .Required()
                    .NotLongerThan(18);

        var contractInfoConfigurator = configurator.GoTo(x => x.ContactInfo);

        contractInfoConfigurator.Target(x => x.Email)
                                .InvalidIf(x => !x.Email.Contains("@"), x => new InvalidEmailText())
                                .RequiredIf(x => string.IsNullOrEmpty(x.Phone));

        configurator.Target(x => x.UserGroupIds.Each())
                    .InvalidIf(x => x.UserGroupIds.Count(id => x.UserGroupIds.Current() == id) > 1, 
                               x => new UserGroupIdMustBeUniqueText());
    }
}
```

We use the configurator's method `Target` to specify a path to a property that we want to validate.
After the `Target` method we can call one or more validation methods such as `RequiredIf` and `InvalidIf`.
You can see all available validation methods in the [MutatorsConfiguratorExtensions](https://github.com/skbkontur/GrobExp.Mutators/blob/master/Mutators/MutatorsConfiguratorExtensions.cs) or you can implement your own validation method.
These methods take a lambda expression from `TData` to `bool?` as a `condition` parameter.
If the condition is satisfied, then the corresponding validation result will have type 'Error', if the condition is not satisfied, then the result will have type 'Ok'. 

### Message parameter

Some validation methods (for example the `InvalidIf` method) require a `message` parameter, which is a lambda expression returning a class inherited from the `MultiLanguageTextBase` class.
This class is meant to provide a validation message for multiple languages, you can see [ValueMustBeEqualToText](https://github.com/skbkontur/GrobExp.Mutators/blob/master/Mutators/Validators/Texts/ValueMustBeEqualToText.cs) as an example.

### How to get a validation function

The `DataConfiguratorCollectionBase` class exposes the public method `GetMutatorsTree`, which returns the `MutatorsTreeBase<TData>` class.
Meaning of this class is not of our interest at the moment, it is suffice to say that this class is an intermediate representation of the validations we set and we can obtain a validation function from it by calling the `GetValidator` method.

### Validation result

The validation function returned by the `GetValidator` method returns a `ValidationResultTreeNode` value.
It follows that the result of a document validation is a tree reflecting the document structure and the `GetValidator` method returns the root of that tree.
Each node of the tree contains the result of all validations bound to this node.
You don't need to worry about the validation result tree because `ValidationResultTreeNode` implements C# iterator pattern, so you can obtain the `IEnumerable<FormattedValidationResult>`.
The `FormattedValidationResult` class has properties `Type`, `Message`, `Path` and other properties with information about executed validations.

### TODO: Goto method

### TODO: If method

### TODO: MutatorsContext

### TODO: DataConfiguratorCollection constructor parameters.