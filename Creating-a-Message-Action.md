Creating a Message Action
=========================

A **Message Action** is a method on a Service that allows a Flow to perform a task, like "Send an Email" or "Mark as
Completed".

The Java SDK provides 2 ways to create a Message Action in your service - using annotations (recommended) or using
inheritance. Follow these instructions and you should have a working Message Action in no time!

## Annotation Style (Recommended)

There are 2 annotations in the Java SDK that you use to create a Message Action:
* `@TypeElement`
* `@TypeProperty`
    
### @TypeElement

The `@TypeElement` annotation is used on a class to indicate that the SDK should parse it as a Type Element. This means
that when you add the Service to your Flow using the Draw Tool, this class will be added to the Service Description,
allowing you to be able to use it in your Flow just like any other Type.

#### Annotation Elements

* **name()** (required) - this is used to define the name of the Type, as seen by ManyWho
* **summary()** - this is used by ManyWho to provide a human-readable description of the Type

#### Usage

The following example will create a Type with no properties called **Account**, which will be automatically included in
your Service Description:

````java
import com.manywho.sdk.services.annotations.TypeElement;

@TypeElement(name = Account.NAME)
public class Account {
    public final static String NAME = "Account";
    
}
````

### @TypeProperty

The `@TypeProperty` annotation is used on fields in a class that already has the `@TypeElement` annotation. They are also
automatically included in the Service Description, are able to be used as bound fields in a Flow, and can be used to
store values inside your Service.
 
#### Annotation Elements

* **name()** (required) - this is used to define the name of the Property, as seen by ManyWho
* **contentType()** (required) - used by ManyWho to determine the kind of value this property can hold. Must be a value
from the `ContentType` enum
* **bound()** (default **true**) - determines whether any bindings will be automatically generated for this Property in the Service
Description, so they can be used in Database Loads and Saves.

#### Usage

The following example will create 4 properties on a Type, each of a different `ContentType`, but the `Contracts`
property won't be returned in a Database Load:

````java
import com.manywho.sdk.enums.ContentType;
import com.manywho.sdk.services.annotations.TypeElement;
import com.manywho.sdk.services.annotations.TypeProperty;

@TypeElement(name = Account.NAME)
public class Account {
    public final static String NAME = "Account";

    @TypeProperty(name = "Name", contentType = ContentType.String)
    private String name;

    @TypeProperty(name = "Age", contentType = ContentType.Number)
    private int age;
    
    @TypeProperty(name = "Address", contentType = ContentType.Object)
    private Address address;

    @TypeProperty(name = "Contracts", contentType = ContentType.List, bound = false)
    private List<Contract> contracts;
}
````