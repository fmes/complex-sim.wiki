#Event-driven simulation
 
In the following, we'll refer to the sample in  [sample_engine_event_driven.c] (https://github.com/fmes/complex-sim/blob/master/samples/sample_engine_event_driven.c)

After basic header inclusions, 

```
#include "cs_engine.h"
```

there is an event-handler definition:

```
cs_eh_status ev_handler(cs_event_t *ev, cs_event_manager_t *evm){
...
}
```

which  discussed at the end of this tutorial. 

In a typical general purpose simulation, the three components are the _engine_, the _timer_ and the _event_ _manager_. In the code below we set up an event driven simulation (_EVENT_DRIVEN).

```
sim_type_t stype = EVENT_DRIVEN;
cs_engine_t *engine;
cs_timer_t *timer;
cs_event_manager_t *evm;
```

The following code shows the initialization of the _timer_ and the _event_manager_.

```
timer = (cs_timer_t*) calloc(1, sizeof(cs_timer_t));
cs_init_timer(timer, "CLOCK_TEST");

evm = (cs_event_manager_t *) malloc(sizeof(cs_event_manager_t));
cs_init_event_manager(evm, 10, timer, stype);
cs_evm_install_handler(et[i], ev_handler, evm);
```

Still looking at the code above, the arguments of the function {{{cs_init_event_manager()}}} are: 

 * A valid pointer to {{{cs_event_manager_t}}}. 
 * The number of workers which will serve the simulation concurrently.
 * The timer.
 * The type of the simulation.

The second argument is relevant because the event manager is served by a dedicated workerpool (a pool of thread) by which events can be processed concurrently. 

The number of workers must be at least 2 because one of them runs the main loop of the Event Controller, which dispatches event processing to the other workers.

The event controller synchronizes itself with on the timer during the simulation.

Setting up the main engine is even simple: 

```
engine = malloc(sizeof(cs_engine_t));
cs_init_engine(engine, 5 /* nworkers */)
```

it only requires to specify the number of workers for its own workerpool. The workerpool runs all the user-defined activities.

We also have to install at least one event handler. The user should install an event handler for each type of event to be catched in the simulation, as in the code below: 

```
const cs_event_type_t et[7] = {"T0", "T1", "T2", "T3", "T4", "T5", "T6"};
// ...
for(i=0; i<7; i++){
    if(cs_evm_install_handler(et[i], ev_handler, evm)!=0){
      //report failure [..]
      }	
  }
```

In the case above, we previously defined seven types of events. Thereafter, by the API function {{{ cs_evm_install_handler }}} we installed the same handler for all of them (in a few steps we will see also the event handler). It takes three arguments: 
 * the type of the event
 * the event handler (the function pointer, i.e. the name of the function)
 * the pointer to the event manager 

Just before starting the simulation, a ``starting event'' is set and scheduled to be thrown at time 4. 

```
cs_event_type_t st = (rand() %2 == 0 ? et[0] : et[1]);
//...
cs_event_t *ev_start = CS_NEW_EVENT(1);
CS_EVENT_SET_TYPE(ev_start,st);
//...
cs_evm_schedule_event(ev_start, (cs_clockv) 4, evm);
```

The API function {{{cs_evm_schedule_event()}}} should/can be used inside user-defined activities and/or within the body of the event handlers. It takes three arguments: 
 * the pointer to the event
 * the time at which the event must be thrown 
 * the pointer to the event manager

The final setup is performed by the following code: 

```
/* Setup the simulation */
cs_set_sim_type(engine, stype);
cs_set_event_manager(engine, evm);
cs_set_timer(engine, timer);
```

Finally, the API function {{{cs_sim_start()}}} starts the simulation:

```
/* start the simulation */
cs_sim_start(engine);
```

The engine is responsible for coordinating the activity of the other ``actors'' (in this case only the event manager). It synchronizes itself with them through the API function {{{cs_time_sync()}}} (not shown in this code), which is called by every actor when the activities for the single time step have been completed.

Finally, lets have a look at the event handler:

``` if(CS_EV_IS_TYPE(ev, et[0])){

cs_eh_status ev_handler(cs_event_t *ev, cs_event_manager_t *evm){
  //the sequence of events is T0->T2
  //or T1->T3,T4
  cs_event_t *eva;
  int n = 0; int i;

  if(CS_EV_IS_TYPE(ev, et[0])){ //T0 --> T2
    n = 1;
    eva = CS_NEW_EVENT(n);
    CS_EVENT_SET_TYPE(eva,et[2]);
  }

  else if(CS_EV_IS_TYPE(ev, et[1])){ //T1 --> T3,T4
    n = 2;
    eva = CS_NEW_EVENT(n);
    CS_EVENT_SET_TYPE(eva,et[3]);  //T3
    CS_EVENT_SET_TYPE(&(eva[1]),et[4]);  //T4
  }

  for(i=0; i<n; i++){
    if(cs_evm_schedule_event(&(eva[i]), cs_get_clock(CS_EVM_TIMER(evm))+1 /* next time */, evm)!=0){      
      return CS_EH_ERROR;
    }
  }
  return CS_EH_NORMAL;
}
} 
```

An event handler must return a specific exit status ({{{cs_eh_status}}}),  {{{CS_EH_NORMAL}}} or {{{CS_EH_ERROR}}}. It takes two arguments, the event itself and the pointer to the event manager. 

The pointer to the event manager is useful within the handler to retrieve some context information, as the pointer to the clock, e.g. by {{{CS_EVM_TIMER(evm)}}}.

An event is a simple data structure to which the user can optionally attach some data. An event-type must be always associated to the event, attaching some data is not mandatory.

In the code above, a chain of events is simulated. Depending of the event type, which is checked by the macro {{{CS_EV_IS_TYPE}}} some actions are performed: if the event is of type {{{T0}}}, then one more event {{{T2}}} will be scheduled (we will see how in the following); if instead the event is {{{T1}}} two events are scheduled, two more events, {{{T3}}} and {{{T4}}}, are scheduled.