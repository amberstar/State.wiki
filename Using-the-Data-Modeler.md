
**Note:** You enter the keys and values below into the user-info section of the data modeler inspector window when you want to use the options.


#####Terminology:
In the modeler an Entity will correspond to a struct or an enum in your model code. Attributes of entities will correspond to properties of structs, or cases for enums.
Relationships represent composition. A one-to-many relationship results in collection of elements being composed in the "one" side of the relationship. A one-to-one relationship is a simple composition. A relashionship to an enum corosponds to a property represented by the enum type with it's value being one of the enum cases.



### Entity Key-Value Reference
| Key                              | Description                | Values            |
| -------------------------------- | -------------------------- | :----------------:|
| `Spot.Enum` | Specify entity is an enum. All attributes are considered cases of the enum. Specify raw value type with `STModel.Type` . *required for enums. | `YES`, `NO` |
| `Spot.Type`       | Raw value type for  enum. *required for enums.| The exact name of the type to use as the raw value type for the enum entity.  |

### Attribute Key-Value Reference
| Key                              | Description                | Values            |
| -------------------------------- | -------------------------- | :----------------:|
| `Spot.Immutable`    | Specify an attribute is immutable (code will use `let` instead of `var` for the property) | `YES`, `NO` |
| `Spot.Type`       | The type of the attribute. Useful for specifying a custom type for an attribute. (select "undefined" in the inspector window when using this option)| The exact name of the type to use for entity.  |
| `Spot.Value`	| The raw value of the enum case. used when entity is an enum. each attribute is considered a case of the enum. the value specified is the raw value of the current case. *required for enums. | The exact value of the case. (strings must be in quotes)

### Relationships Between Entities
One to One, and One to Many single direction relationships are supported. One-to-many uses a typed array property.

### Enums
Raw value enums can be modeled in the modeler using the options noted in the key-value reference. Associated types are not supported, or must be implemented the old way, like an animal. (note you can however implement the Decodable, and Encodable protocols to support serialization yourself. While the API is a little verbose, it's still fairly straightforward.

### Transformables:(experimental)
Set an attribute type as transformable in the data modeler, and enter a value transformer name. The value transformer name entered must be of a type that implements the [ValueTransform] (https://github.com/amberstar/Spot/blob/master/Spot/Transforms/ValueTransform.swift) protocol. Your model will automatically use the transform type to transform the attribute when encoding and decoding the element.

### Optionals:
Select the optional check box for an attribute in the data modeler inspector window and the attribute will be implemented as an optional.

### Protocols:
Protocols are not generated, but you can model an Abstract Entity type that represents a protocol, and set it as the parent of any Entity you wish. This will declare the Abstract entity name as a protocol in the struct declaration.

### Data Modeler Notes:

- You must always enter a class name for entities or no code will be generated for that entity. (you will forget to do this, and things wont build. I warned you)
- Int16, Int32 or Int64 are all currently implemented as Int.
- If you enter a custom type using `Spot.Type` key, remember to select "undefined" as the type in the attribute option type.
- Do not link the .xcdatamodel file to your target, that's just asking for trouble. Leave the model file in your project, but just uncheck it so it doesn't link to any of your targets.
- When adding or renaming entities in your model, remember that you may need to copy the new generated files in to your project. (re-naming entities generates new files).
- Recursive type references are not supported  with swift structs without boxing, therefore be sure not to generate circular dependancies in the modeler.
- tip: You can implement your model container in the modeler. For example: Let say you want to create a model item called to-do. You can create a container item called `To-dos, with a one to many relationship. You can have more than one, one-to-many relationships, so you can have completed to-dos as a second relationship to the same container. By modeling your container, it gives you the ability to store and load the entire collection as one group. It also creates an ideal container object to implement your model substrate.
- tip: You do not have to have one entire model tree. You can implement sub-trees, or individual model entities as needed. Heck, you can even have more then one model design file if need be.
