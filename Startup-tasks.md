# Startup tasks

A domino-mvp module can register any number of startup tasks, a startup task will be executed after all domino-mvp modules are configured and right before firing the main event, the event is automatically fired by the domino-mvp framework once every thing is set up and all startup tasks are executed, think of this event as your application entry point.

