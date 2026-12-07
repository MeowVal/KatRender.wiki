# Event-driven ECS/ECS with an Event Bus,why?
Because inheritance can be a pain. Better data oriented performance for updating a lot of data like transforms. Better separation of responsibilities. In short its easier to extend when adding new features. Scales better with multiple people working on the code base. Also addresses some of the down sides of Pure ECS and Pure Event driven architecture at the cost of some control-flow clarity.

#
