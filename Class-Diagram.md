
```mermaid
---
title: CoCo
config:
  look: handDrawn
  theme: neutral
---
classDiagram
    
    direction LR

    class coco_core {
        #Environment* env
        +create_type(string name, string description, json&& props) type
    }

    class coco_db {
        +create_type(coco_core& cc, string name, string description, json&& props) type
    }

    class mongo_db {
        +create_type(coco_core& cc, string name, string description, json&& props) type
    }

    class coco_executor {
        executor_state_changed(executor_state state)
        tick(rational &time)

        starting(vector~atom~ &atms)
        start(vector~atom~ &atms)

        ending(vector~atom~ &atms)
        end(vector~atom~ &atms)
    }

    coco_core "1" *-- "1" coco_db
    coco_core "1" *-- "*" coco_executor
    coco_db <|-- mongo_db
```