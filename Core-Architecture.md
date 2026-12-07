# Entity Component System
The engine uses an ECS architecture.
Example:

World 

├── Entities

├── Components

└── Systems

Responsibilities:
* Entities are identifiers.
* Components store data only.
* Systems contain behavior.

# Event System
Systems communicate through an event bus.
Example:

System A

    ↓

Event

    ↓

System B

System C

System D

Events are intended for:

* Cross-system communication
* Lifecycle notifications
* User input
* Asset notifications

Events are not intended to replace simulation updates.