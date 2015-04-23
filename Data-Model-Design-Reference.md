


### Entity Key-Value Reference
**Note:** You enter the keys and values below into the user-info section of the data modeler inspector window when you want to use the options.

| Key                              | Description                | Values            |
| -------------------------------- | -------------------------- | :----------------:|
| `Spot.Enum` | Specify entity is an enum. All attributes are considered cases of the enum. Specify raw value type with `Spot.Type` . *required for enums. | `YES`, `NO` |
| `Spot.Type`       | Raw value type for  enum. *required for enums.| The exact name of the type to use as the raw value type for the enum entity.  |

### Attribute Key-Value Reference
**Note:** You enter the keys and values below into the user-info section of the data modeler inspector window when you want to use the options.

| Key                              | Description                | Values            |
| -------------------------------- | -------------------------- | :----------------:|
| `Spot.Immutable`    | Specify an attribute is immutable (code will use `let` instead of `var` for the property) | `YES`, `NO` |
| `Spot.Type`       | The type of the attribute. Useful for directly specifying the type of the attribute. For example, `[String : Int]` would specify to use a Dictionary of String, Ints for this property. (select "undefined" in the inspector window when using this option)| The exact name of the type to use for entity.  |
| `Spot.Value`	| Specify a default value for a property. (only supported for non-optional properties) The raw value of the enum case. used when entity is an enum. each attribute is considered a case of the enum. the value specified is the raw value of the current case. *required for enums. | The exact value of the case.

### Relationships Between Entities
One to One, and One to Many single direction relationships are supported. One-to-many uses a typed array property.

### Enums
Raw value enums can be modeled in the modeler using the options noted in the key-value reference. Associated types are not supported, or must be implemented the old way, like an animal. (note you can however implement the Decodable, and Encodable protocols to support serialization yourself. While the API is a little verbose, it's still fairly straightforward.

### Transformables:
Set an attribute type as transformable in the data modeler, and enter a value transformer name. The value transformer name entered must be of a type that implements the [ValueTransform] (https://github.com/amberstar/Spot/blob/master/Spot/Transforms/ValueTransform.swift) protocol. Your model will automatically use the transform type to transform the attribute when encoding and decoding the element.

### Optionals:
Select the optional check box for an attribute in the data modeler inspector window and the attribute will be implemented as an optional.

### Default Values:
You can specify a default value in the inspector window, or use `Spot.Value` in the user-info section to give a property a default value.This is only supported for non-optional types. See rdar//:20674653
### Protocols:
Protocols are not generated, but you can model an Abstract Entity type that represents a protocol, and set it as the parent of any Entity you wish. This will declare the Abstract entity name as a protocol in the struct declaration.

### Versioning:
You can add a versionHashModifier to each entity in your model design. This value along with the versionHash are imported in to the code generated and used in the migration scheme of spot.

### Data Modeler Notes:

- You must enter a class name for entities or no code will be generated 
- Int16, Int32 or Int64 are all implemented as Int.
- If you enter a custom type using `Spot.Type` key, it will override the type in the attribute type option list.
- No need to link the .xcdatamodel file to your target.
- Recursive type references are not supported  with swift structs without boxing, therefore be sure not to generate circular dependancies in the modeler.
