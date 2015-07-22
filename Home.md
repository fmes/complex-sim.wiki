#Tutorial

A simulation can be _event-driven_ or _activity-driven_. In both cases the simulation is performed by events and activities.

##Activity-driven
 * A number of user-defined activities must be attached to the engine.
 * One or more event-handler can be declared, but their declaration is not mandatory.
 * The user has to define (and attach) a _termination_ _function_. The simulation will end once the termination function returns a value different than false.

##Event-driven
 * at least an event-handler must be defined.
 * at least one event must be scheduled in order to start the simulation.
 * user-defined activities can be attached to the engine as well. 
 * the simulation will end once the event-queue becomes empty.

 
The engine will run all the activities at any time-step with a certain level of concurrency (details are explained below). The event manager will manage events with a certain level of concurrency, synchronizing itself with the engine.

[EventDrivenSimulation Event driven simulation]

[ActivityDrivenSimulation Acticity driven simulation]