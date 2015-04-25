You can design the following types of enums in the Xcode data modeler:
* enums
* raw value enums
* enums with cases that have associated values


## Enums:
To create an enum in the modeler:

1. Add the key `Spot.Enum` and the value `YES` to an entity in the user info area of the inspector to specify an entity as an enum.
 
2. Add attributes to create cases for the enum. The name of the attribute becomes the name of the case.(but will be capitalized)

## Raw value enums:
Raw value enums are enums that have a type, and each case has a value called the raw value. To create raw value enums in the modeler:

1. Specify an entity as an enum as described in the enum section

2. Add the `Spot.Type` key  to **Entity** in the user-info part of the inspector 

3. Specify a type in the value field of the `Spot.Type`. 

4. Add attributes to create cases for the enum. The name of the attribute becomes the name of the case. 

5. Add the `Spot.Value` key and a value to each **Attribute** in  the user info inspector to specify the raw value of each enum case.

Notes:
* Raw values enum types can be any type including other model entities
* Optionals and transforms are not supported for raw value types

## Associated values for enum cases:
One or more enum cases can hold an associated type. There are two ways to specify the associated value type of an enum case depending on the type.

#### Specifying an associated type for an enum case:
* Add the key `Spot.Type` to the user info section of the inspector for the attribute and specify a value 
type in the value field.

#### Specifying an associated type for an enum case when the type is a model entity:
*  Create a relationship to another model entity to specify the value type as the destination entity type.

#### Associated transformable values
If a value type you are specifying is a transformable value type:

1. Specifying the type with the `Spot.Type` key in the user info area of the inspector

2. select Transformable in the Attribute Type selection in the inspector

3. enter a value transformer name in the inspector. The value transformer name entered must be of a type that implements the ValueTransform protocol. Your model will automatically use the transform type to transform the associated vale when encoding and decoding the enum.


