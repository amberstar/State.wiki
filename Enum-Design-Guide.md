You can design the following types of enums in the Xcode data modeler:
* basic enums
* raw value enums
* enums with associated values


## Basic enums:
Basic enums are non-raw value enums with cases. Add the key `Spot.Enum` and the value `YES` to an entity in the user info area of the inspector to specify an entity as an enum. Add attributes to create cases for the enum. The name of the attribute becomes the name of the case.(but will be capitalized)

## Raw value enums:
Raw value enums are just like basic enums except the enum has a type, and each case has a value. To specify the enum as a raw value enum first start by specifying the entity as an enum as mentioned in the basic enum section. Then add the key `Spot.Type` to the user-info part of the inspector and specify a type in the value field. Now that the enum has a type, it is a raw-value enum. Add attributes to create cases for the enum. The name of the attribute becomes the name of the case. Add `Spot.Value` key and a value to the user info inspector to each attribute to specify the raw value of each case.

Notes:
* Raw values can be other model types
* Optionals and transforms are not supported for raw value types

## Associated value enums:
Associated value enums are like basic enums, except one or more of the cases can hold an associated type. There are two ways to specify the associated value type of an enum.
1. Add the key `Spot.Type` to the user info section of the inspector for the attribute and specify a value type in the value field.
2. Create a relationship to another model entity to specify the value type as the destination entity type.

#### Associated transformable values
If a value type you are specifying is a transformable value, there is an additional step required to specify it as transformable. In addition to specifying the type with the `Spot.Type` key, you must select Transformable in the Attribute Type selection in the inspector, and enter a value transformer name.he value transformer name entered must be of a type that implements the ValueTransform protocol. Your model will automatically use the transform type to transform the attribute when encoding and decoding the element.


