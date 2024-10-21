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

# Reactive Rules

Reactive rules allow CoCo to dynamically respond to changes in objects. These rules are defined using the [CLIPS](https://www.clipsrules.net) language. CoCo generates facts that represent types, objects, and their static and dynamic properties. It is then possible to define rules such that when these facts match the conditions specified in the rules, the rules are triggered.

## Facts Representation

For each type, CoCo creates a fact in the form of `(type id name description)`, which indicates the type's ID, name, and description. Additionally, inheritance relationships between types are modeled with facts like `(is_a type_id parent_id)`, which specify a subtype and its parent type.

For each object, CoCo creates a fact in the form of `(item id)`, representing the object's ID. There is also a set of facts `(is_instance_of item_id type_id)` that link each object to its corresponding type, showing the object ID and its type ID.

### Properties Facts

The fact names for properties depend on the type of the object, the name of the property, and whether it is static or dynamic. For static properties, the fact is named `<Type>_<Property>`, while for dynamic properties, it is named `<Type>_has_<Property>`. Here:

`<Type>` is the name of the object type.
`<Property>` is the name of the property.
These facts include:

`item_id`: Indicates the ID of the object that has the property.
A slot named after the property, indicating its value.

For dynamic properties, an additional `timestamp` slot records when the property was last updated.

For example, a fact like `User_name` could be used to store user names. The fact `(User_name (item_id alice_id) (name "Alice"))` indicates that the user with ID `alice_id` has the name `"Alice"`.

## Defining Reactive Rules

The CoCo server allows the definition of new reactive rules via `POST` requests to the `/reactive_rules` endpoint. The request body must contain a JSON structure that includes the rule's name and its definition written in the CLIPS language.

For example, the following request defines a rule that is triggered every time an rPPG sensor, associated with a kit and a user, produces new data:

```json
{
  "name": "rppg_rule",
  "content":
  "(defrule rppg_rule
    (rPPG_has_HR (item_id ?rppg) (HR ?hr) (timestamp ?timestamp))
    (rPPG_has_BR (item_id ?rppg) (BR ?br) (timestamp ?timestamp))
    (rPPG_has_SpO2 (item_id ?rppg) (SpO2 ?spo2) (timestamp ?timestamp))
    (rPPG_has_user (item_id ?rppg) (user ?user))
    =>
    (add_data ?user (create$ HR BR SpO2) (create$ ?hr ?br ?spo2) ?timestamp))"
}
```

This rule listens for heart rate (`HR`), breathing rate (`BR`), and oxygen saturation (`SpO2`) data from an `rPPG` sensor, associates it with a user, and then adds the data to the user's record with a timestamp.

## Extending CLIPS in CoCo

CoCo extends the CLIPS language by introducing custom functions that can be invoked from within the rules. These functions control the behavior of the framework, offering advanced capabilities to manage and manipulate data dynamically.

### The `add_data` Function

The `add_data` function updates an object's dynamic properties with new values. It takes the following parameters:

 - Object ID: The ID of the object to which data is being added.
 - Multislot of property names: A multislot that holds the names of the dynamic properties being updated.
 - Multislot of property values: The new values for the dynamic properties.
 - Timestamp (optional): The timestamp of when the update is made.

For example, in the previous rule, when a sensor with ID `?rppg` publishes new data like heart rate (`?hr`), breathing rate (`?br`), and SpO2 (`?spo2`), these values are assigned to the corresponding properties `HR`, `BR`, `SpO2` of a user `?user`, provided that the sensor is associated with a user via dynamic properties.

## Creating a Solver: `new_solver_rules` and `new_solver_script`

`new_solver_rules`

This function creates a new solver for solving deliberative tasks. It takes two parameters:

 - Purpose: A symbolic field that indicates the goal of creating the solver.
 - Deliberative rule names: A string multifield containing the names of deliberative rules to be used in solving the problem.

As a result, CoCo creates a fact of type `solver`, with fields such as:

`id`: The ID of the new solver.
`purpose`: The solver's goal.
`state`: The current state of the solver, which can be one of the following:
`Reasoning`
`Idle`
`Adapting`
`Executing`
`Finished`
`Failed`

Reactive rules can respond to this fact based on the current environment's state.

`new_solver_script`

For simpler cases, CoCo provides the new_solver_script function. It takes:

 - Purpose: A symbolic field indicating the solver's goal.
 - RiDDLe script: A RiDDLe script defining the deliberative problem to solve.

## Starting Execution: `start_execution`

Once a solution is found, the solver moves from the `Reasoning` state to the `Idle` state. At this point, the solution can be executed by invoking the `start_execution` function with the solver's ID. This can be included in a rule like the following:

```clips
(defrule start_execution 
  (solver (id ?id) (state Idle)) 
  => 
  (start_execution ?id))
```

During execution, the solver must dynamically verify the executability and completion of activities. Execution occurs in real-time, and conditions may change between plan generation and activity execution.

## Executability: `starting` and `ending` Functions

`starting`

This function checks if an activity can be started. It takes the following parameters:

 - Solver ID: The ID of the solver.
 - Predicate type: A symbol representing the RiDDLe predicate of the activity type.
 - Multifield of symbols: Parameters of the activity.
 - Multifield of values: Values of the parameters.

The function returns:

`TRUE`: If the activity can be started.
`FALSE`: If it cannot.
`Multifield (optional)`: The estimated delay for executability if the activity is not immediately executable.

`ending`

This function checks if an activity can be completed. It takes:

 - Solver ID: The ID of the solver.
 - Task ID: The ID of the activity to complete.

By default, CoCo provides an empty implementation of these functions, returning `TRUE`. However, for more complex behavior, these functions should be overridden in reactive rules to tailor the system's response to dynamic conditions.

### Task Creation

If the activities are executable, CoCo creates a task fact for each running activity. This fact contains:

 - `id`: The ID of the task.
 - `task_type`: The activity type, corresponding to the RiDDLe predicate.
 - `pars`: A multifield of symbols representing the activity's parameter names.
 - `vars`: A multifield representing the values of the parameters.

Reactive rules can then respond to the introduction of these facts and define the system's behavior. Once activities are completed, these facts are automatically retracted.

## Dynamic Adaptation of Activities: `delay_task`, `extend_task`, and `failure`

`delay_task` and `extend_task`

During execution, start and end times for activities may need to be modified. The functions `delay_task` and `extend_task` achieve this:

 - `delay_task`: Delays the start of an activity.
 - `extend_task`: Extends the end time of an activity.

Both functions take:

 - Solver ID: The ID of the solver.
 - Task ID: The ID of the task to delay or extend.
 - Optional multifield: Defines the delay time.

`failure`

Some activities may fail during execution. The `failure` function informs CoCo of failed activities. It takes:

 - Solver ID: The ID of the solver.
 - Multifield: A multifield of failed task IDs.

CoCo will then generate a new solution excluding the failed activities.

## Solver Adaptation: `adapt_solver_rules` and `adapt_solver_script`

To introduce new goals, CoCo provides two functions:

 - `adapt_solver_rules`: Requires the solver's ID and a multifield of deliberative rule names.
 - `adapt_solver_script`: Requires the solver's ID and a RiDDLe script.

## Destroying a Solver: `delete_solver`

When a solver is no longer needed or becomes inconsistent, it can be destroyed using the `delete_solver` function, which requires the solver’s ID.#

# Deliberative Rules

Deliberative rules in CoCo allow the system to generate activity plans aimed at achieving specific goals in the future. These rules take into account the potential interactions between the activities to foresee and avoid possible problems. CoCo organizes activities to prevent conflicts and ensure smooth execution.

 # Defining Deliberative Rules

Deliberative rules allow CoCo to:

 - Generate future activity plans: By assessing goals and creating a sequence of actions that need to be executed.
 - Handle interactions between activities: By analyzing how different activities might affect each other and organizing them accordingly to avoid conflicts.
 - Avoid conflicts: Through this planning, CoCo can foresee potential issues in advance and ensure that the activities can be executed smoothly without interference.

The CoCo server enables users to define new deliberative rules via a `POST` request to the `/deliberative_rules` endpoint. The request body must be a JSON containing:

 - `name`: The name of the deliberative rule.
 - `content`: The rule definition written in the [RiDDLe](https://github.com/ratioSolver/RiDDLe/wiki) language.
