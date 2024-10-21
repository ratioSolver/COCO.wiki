In order to operate effectively, CoCo requires specific information that defines the types of objects it manages, the format of the data produced, the reactive rules that allow the system to respond to environmental changes, and the deliberative rules that enable CoCo to generate plans over time.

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

# Retrieving Types

To retrieve all types, you can send a `GET` request to the `/types` endpoint.
To retrieve a specific type, you can use the ID of the type in a `GET` request to `/type/<id>`, where `<id>` is the ID of the desired type.
Alternatively, if you know the name of the type, you can retrieve it by sending a `GET` request to `/type?name=<name>`, where `<name>` is the name of the desired type.
This flexibility in knowledge definition and retrieval allows CoCo to handle a wide variety of data models and system behaviors dynamically, making it highly adaptable for different application domains.

