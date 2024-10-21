In order to operate effectively, CoCo requires specific information that defines the types of objects it manages, the format of the data produced, the reactive rules that allow the system to respond to environmental changes, and the deliberative rules that enable CoCo to generate plans over time.

# Types

The CoCo server allows for the definition of this knowledge through REST services. In particular, a `POST` request to the `/type` endpoint enables the creation of new object types. The body of the request should contain a JSON structure that includes the following information:

 - `name`: The name of the type.
 - `description` (optional): A description of the type.
 - `static_properties` (optional): Static properties that all instances of the type must have.
 - `dynamic_properties` (optional): Dynamic properties that can change and must also be defined for instances of the type.
 - `parents` (optional): Types from which the new type inherits properties.

For example, the following JSON body defines a new type called User:

```json
{
  "name": "User",
  "description": "User type",
  "static_properties": {
    "name": { "type": "string" }
  },
  "dynamic_properties": {
    "age": { "type": "integer", "min": 0, "max": 120 }
  }
}
```

The server will create a new type according to the provided specifications and return a JSON response containing the description of the newly created type, including the ID assigned to it.

### Retrieving Types

To retrieve all types, you can send a `GET` request to the `/types` endpoint.
To retrieve a specific type, you can use the ID of the type in a `GET` request to `/type/<id>`, where `<id>` is the ID of the desired type.
Alternatively, if you know the name of the type, you can retrieve it by sending a `GET` request to `/type?name=<name>`, where `<name>` is the name of the desired type.
This flexibility in knowledge definition and retrieval allows CoCo to handle a wide variety of data models and system behaviors dynamically, making it highly adaptable for different application domains.

## Properties

CoCo allows the definition of various property types to meet different modeling needs. For some properties, additional information can be specified, which can be useful for validating data formats (e.g., minimum and maximum values for an integer) or providing default values when none are supplied.

The available property types include:

 - `boolean`: A boolean data type that can take on the values `true` or `false`.
 - `integer`: A numerical data type for integers. You can specify a minimum (`min`) and maximum (`max`) value to constrain the range of allowed values.
 - `float`: A floating-point numerical data type. Similar to integers, you can specify a minimum (`min`) and maximum (`max`) value.
 - `string`: A text data type that can hold any sequence of characters.
 - `symbol`: A symbolic data type that can take on a predefined value (e.g., `High`, `Medium`, or `Low`). You can define an allowed set of values through the `values` field, which accepts an array of options. Additionally, using the `multiple` field (a boolean), you can indicate whether the property can hold multiple values simultaneously.
 - `item`: A data type that can reference an object defined in the CoCo environment. You can restrict the type of object allowed by specifying its `type_id` (the ID of the type). Similarly, the `multiple` field (a boolean) can indicate whether multiple values are allowed.
 - `json`: A complex data type that can hold a JSON object. You can enforce a specific data structure by providing a schema via the `schema` field.

### Static and Dynamic Properties

There are two categories of properties in CoCo: _static_ and _dynamic_.

*Static properties*: These are used to store information that does not change, or changes very rarely, over time. Examples of static properties include an individual's first and last name.

*Dynamic properties*: These are properties that can change over time. Changes to dynamic properties are stored in a database so that they can be retrieved and analyzed later. For example, you might visualize changes in dynamic properties over time using graphs or reports.

This flexible property system allows you to model diverse data structures and object behaviors within the CoCo environment, ensuring that you can manage both constant and evolving data with ease.

# Objects

Once types are defined, objects can be created as instances of those types. To define an object, you will need the ID of the type and the values for its static properties. The CoCo server allows object creation through a `POST` request to the `/item` endpoint. The request body should contain a JSON structure that includes the type ID and the static properties of the new object.

For example, the following request creates a new user, assuming the ID of the previously defined `User` type is `user_type_id`:

```json
{
  "type": "user_type_id",
  "properties": {
    "name": "Alice"
  }
}
```

## Retrieving Objects

You can retrieve all objects by sending a `GET` request to the `/items` endpoint. Additionally, you can filter the retrieved objects by specifying the type:

To filter by ID, use `/items?type_id=<ID>`, where `<ID>` is the type's ID.
To filter by name, use `/items?type_name=<name>`, where `<name>` is the name of the type.
For instance, a `GET` request to `/items?type_name=User` will return all instances of the `User` type.

This system allows for easy creation and retrieval of objects based on their types, providing a flexible way to manage different entities within the CoCo environment.

