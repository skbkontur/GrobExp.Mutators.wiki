### Getting started

Mutators library provides a way to define document validations. By document we mean a C# class with some fileds and/or properties that in turn can be classes, structures, arrays or basic language types. For example:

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

In order to use Mutators validation mechanics we should create a class derived from the abstract class `DataConfiguratorCollectionBase<TData>` with `UserData` as it's generic type parameter. Then we should provide an implementation for abstract method `Configure`. In this method you can set validation rules using `configurator` parameter.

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

`DataConfiguratorCollectionBase` exposes the public method `GetMutatorsTree`, which returns `MutatorsTreeBase<TData>` class. Meaning of this class is not of our interest at the moment, it's suffice to say that this class is an intermediate representation of the validations we set, and we can obtain a validation function from it by calling `GetValidator` method.

### Validation result

The validation function returned by `GetValidator` method returns value of type `ValidationResultTreeNode`. It follows that the result of a document validation is a tree reflecting the document structure and `GetValidator` returns the root of that tree. Each node of the tree contains result of all validations bound to this node. You don't need to worry about the validation result tree because `ValidationResultTreeNode` implements C# iterator pattern, so you can obtain `IEnumerable<FormattedValidationResult>`. `FormattedValidationResult` has properties `Type`, `Message`, `Path` and other properties with information about executed validations.