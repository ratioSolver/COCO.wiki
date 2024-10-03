
```mermaid
---
title: CoCo
config:
  look: handDrawn
  theme: neutral
---
classDiagram

    class coco_core {
        #Environment* env
        +create_type(string name, string description, json props) type
        +get_type(string id) types
        +get_type_by_name(string name) type
        +get_types() list~type~
        +set_type_name(type tp, string name)
        +set_type_description(type tp, string description)
        +set_type_properties(type tp, json props)
        +set_type_parents(type tp, list~type~ tps)
        +set_type_static_properties(type tp, list~property~ props)
        +set_type_dynamic_properties(type tp, list~property~ props)
        +delete_type(type tp)
        +create_item(type tp, json props) item
        +get_item(string id) item
        +get_items()
        +set_item_properties(item itm, json props)
        +set_item_value(item itm, json val)
        +delete_item(item itm)
    }

    class property {
        -string name
    }

    class type {
        -string id
        -string name
        -map~string,property~ static_properties
        -map~string,property~ dynamic_properties
        +set_name(type tp, string name)
        +set_description(type tp, string description)
        +set_properties(type tp, string props)
        +set_parents(type tp, list~type~ tps)
        +set_static_properties(type tp, list~property~ props)
        +set_dynamic_properties(type tp, list~property~ props)
    }

    class item {
        -type tp
        -string id
        -json properties
        -json value
        +set_ptoperties(json props)
        +set_value(json val)
    }

    class coco_db {
        -map~string,type~ types
        -map~string,item~ items
        +create_type(string name, string description, json props) type
        +get_type(string id) types
        +get_type_by_name(string name) type
        +get_types() list~type~
        +set_type_name(type tp, string name)
        +set_type_description(type tp, string description)
        +set_type_properties(type tp, json props)
        +set_type_parents(type tp, list~type~ tps)
        +set_type_static_properties(type tp, list~property~ props)
        +set_type_dynamic_properties(type tp, list~property~ props)
        +delete_type(type tp)
        +create_item(type tp, json props) item
        +get_item(string id) item
        +get_items()
        +set_item_properties(item itm, json props)
        +set_item_value(item itm, json val)
        +delete_item(item itm)
    }

    class mongo_db {
    }

    class executor_state {
        <<enumeration>>
        Reasoning
        Idle
        Adapting
        Executing
        Finished
        Failed
    }

    class executor {
        +adapt(string script)
        +adapt(list~file~ files)
        +start()
        +dont_start_yet(map~atom,rational~ atoms)
        +dont_end_yet(map~atom,rational~ atoms)
        +failure(set~atom~ atoms)
    }

    class solver {
        +read(string script)
        +read(list~file~ files)
        +solve()
    }

    class coco_executor {
        -executor_state_changed(executor_state state)
        -tick(rational time)

        -starting(vector~atom~ atms)
        -start(vector~atom~ atms)

        -ending(vector~atom~ atms)
        -end(vector~atom~ atms)
    }

    coco_core "1" *-- "1" coco_db
    coco_core "1" *-- "*" coco_executor
    coco_db "1" *-- "*" type
    coco_db "1" *-- "*" item
    type "1" *-- "*" property : static
    type "1" *-- "*" property : dynamic
    coco_db <|-- mongo_db
    executor <|-- coco_executor
    executor "1" *-- "1" solver
```