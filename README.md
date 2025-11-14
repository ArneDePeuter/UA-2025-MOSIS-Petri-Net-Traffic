# Assignment 3

*Authors: Arne De Peuter, Patryk Pilichowski*

---

# Intersection

## 1. Petri Net Model

### 1.1 Entry and exits

For each direction we created the following component:
![](./images/intersection_direction_component.png)


### 1.2 Clock
After this we implemented the clock:
![](./images/intersection_clk1.png)
![](./images/intersection_clk2.png)
![](./images/intersection_clk3.png)
![](./images/intersection_clk4.png)

### 1.3 Fairness/Priority/Alternation

For each direction we created the following component:
![](./images/intersection_fair1.png)

And this is the GeneralPrio component:
![](./images/intersection_fair2.png)

## 2. Simulation trace

### 2.1 Situation 1:

> *2 cars arrives from each direction in the first tick. No other cars arrive during the simulation.*

This is the start state, all inputs are empty.
![](./images/sit1/0.png)

This is at the after the first tick. From each direction 2 cars arrived.
![](./images/sit1/sit1_1.png)

After the second tick all cars advanced into the entry roadsegments.
![](./images/sit1/sit1_2.png)

Then a car from the south entered the center, this was because South had priority. The south Entry was also reoccupied by the next car waiting at the S_input queue.
![](./images/sit1/3.png)

The car in the center exited trough the N_Exit. This was undeterministic, since it firstly came from the south it had 3 choices N, E and W. In this same tick West took the center because it had priority. And the W entry was reoccupied because there was a car waiting in the W_input queue.
![](./images/sit1/4.png)

This process is now constantly repeated untill all the cars are at the output. And as expected we have served 8 cars. Again the amount of cars at each output is undeterministic.
![](./images/sit1/final.png)

The simulation is free of deadlock and livelock, it always completes.

### 2.2 Simulation 2:

>*One car arrives alternatingly from each direction until 8 cars have arrived. No other cars arrive during the simulation.*


This is the start state, all inputs are empty.
![](./images/sit2/0.png)

At the first tick a car arrives at the north input
![](./images/sit2/1.png)

At the second tick a car arrives at the east input and the car who was at the north input advanced into the entry road segement.
![](./images/sit2/2.png)

Then the car from the north input took the center, because south had priority but there is no car at the south entry segement so north took it, because it was the only car at an entry segement.
Also a car arrived at the south input.
![](./images/sit2/3.png)

The car which first came from the north took the w exit roadsegment. He couldve chose any of E, S and W.
East took the center because it was the only direction which had an occupied entry segment.
A car also arrives at the w input.
![](./images/sit2/4.png)

This repeats untill 8 cars were totally served. And then we finally are at this state.
![](./images/sit2/final.png)

The simulation is free of deadlock and livelock, it always completes.

## 3. Scripting

### 3.1 Reachability/coverability analysis

> Argue why your solution would (not) produce an infinite reachability graph.

It would produce an infinite reachability graph, because:
- the clock has no termination condition
- there are undeterministic choices between generation of marks and termination of that generation (continuation), for example car arrival

> Generate the reachability graph and discuss any patterns you identify.
> - if your reachability graph is infinite, generate the graph for a representative variant of your model instead.
> Can you add/remove one/multiple place(s)/transition(s)/arc(s) such that the reachability graph becomes finite if it was infinite (or vice-versa)?
> - Your new model does not have to conform to the requirements.

The reachability graph is infinite.
To identify patterns we zoomed in on a certain section.

![](./images/intersection_reach.png)

And a pattern that you see here is a basic clock cycle where no cars can enter the center, West direction had priority, etc... We clearly see our petri nets functionality in this part of the reachability graph.


Because the reachability graph was infinite, I created a variant petri net (`petri_nets/intersection_non_inf.tapn`) which doesn't result in an infite reachability graph.
I removed the cyclic clock and also removed the generation from a car.

In `output/intersection_non_inf_R_graph.dot` you can see the graph output.

The output is reasonable, you cant take priority because there is no car at the entry. You cant take the general, this can be traversed in many paths. Etc... So this reachability graph makes sense and is finite. For many different situations you can place some marks for the initial condition and do tha analysis again. This way you can analyze finite reachability graphs for certain start conditions.

> Generate the coverability graph and discuss any patterns you identify.

![](./images/intersection_cov.png)

Here is a part of the coverability graph.

To bottom petri net state is very explainable.

The first 1 is the center slack. So This is the correct state because we are in the state where we want to enter the center, meaning the slack of the center must be occupied.

Then it says that E_Can_Go is infinite which is a bug in the coverability graph generator, because looking at the petri net this is not possible.

The 4th last omega is W_Output, which is logical because its unbounded.

The pattern we also see from the transitions is trivial coming from the petri nets architecture.

### 3.2 Invariant analysis

> Generate the P-invariants (place-invariants) for the model and explain what they mean in terms of each system's dynamics.

These are the invariants:
```
P-Invariants:
  M(W_Entry_Roadsegment) + M(West.W_Entry_Roadsgment_Slack) = 1
  M(S_Entry_Roadsegment) + M(South.S_Entry_Roadsgment_Slack) = 1
  M(S_Exit_Roadsegment) + M(South.S_Exit_Roadsegment_Slack) = 1
  M(Center) + M(Center_Slack) + M(E_Exit_Roadsegment) + M(East.E_Exit_Roadsegment_Slack) = 2
  M(N_Entry_Roadsegment) + M(North.N_Entry_Roadsgment_Slack) = 1
  M(N_Exit_Roadsegment) + M(North.N_Exit_Roadsegment_Slack) = 1
  M(E_Prio) + M(N_Prio) + M(S_Prio) + M(W_Prio) = 1
  M(W_Exit_Roadsegment) + M(West.W_Exit_Roadsegment_Slack) = 1
  M(E_Entry_Roadsegment) + M(East.E_Entry_Roadsgment_Slack) = 1
  M(E_Exit_Roadsegment) + M(East.E_Exit_Roadsegment_Slack) = 1
  M(Clock.PHASE_end) + M(EPriority.E_Prio_Path) + M(General) + M(NPriority.N_Prio_Path) + M(PHASE_Cars_arriving) + M(PHASE_Clear_Center) + M(PHASE_Clear_Exit_Roadsegments) + M(PHASE_ENTER_ENTRIES) + M(PHASE_Enter_Center) + M(PHASE_Enter_E_Entry_Roadsegment) + M(PHASE_Enter_N_Entry_Roadsegment) + M(PHASE_Enter_S_Entry_Roadsegment) + M(PHASE_Enter_W_Entry_Roadsegment) + M(PHASE_Reset_Came_From) + M(SPriority.S_Prio_Path) + M(WPriority.W_Prio_Path) = 1
  M(Center) + M(Center_Slack) = 1
```



Explanation:
```
M(N_Entry_Roadsegment) + M(North.N_Entry_Roadsgment_Slack) = 1
M(E_Entry_Roadsegment) + M(East.E_Entry_Roadsgment_Slack) = 1
M(W_Entry_Roadsegment) + M(West.W_Entry_Roadsgment_Slack) = 1
M(S_Entry_Roadsegment) + M(South.S_Entry_Roadsgment_Slack) = 1

M(N_Exit_Roadsegment) + M(North.N_Exit_Roadsegment_Slack) = 1
M(E_Exit_Roadsegment) + M(East.E_Exit_Roadsegment_Slack) = 1
M(W_Exit_Roadsegment) + M(West.W_Exit_Roadsegment_Slack) = 1
M(S_Exit_Roadsegment) + M(South.S_Exit_Roadsegment_Slack) = 1

M(Center) + M(Center_Slack) = 1
```
All the above invariants are here because of the slack. The slack is there for boundedness. It is obvious that they must some to 1, other wise this wouldnt imply boundedness.

---
```
M(E_Prio) + M(N_Prio) + M(S_Prio) + M(W_Prio) = 1
```
This implies that there is always only 1 priority equal to 1 at any time, which is what we want with a pass around priority token.

---
```
M(Center) + M(Center_Slack) + M(E_Exit_Roadsegment) + M(East.E_Exit_Roadsegment_Slack) = 2
M(Clock.PHASE_end) + M(EPriority.E_Prio_Path) + M(General) + M(NPriority.N_Prio_Path) + M(PHASE_Cars_arriving) + M(PHASE_Clear_Center) + M(PHASE_Clear_Exit_Roadsegments) + M(PHASE_ENTER_ENTRIES) + M(PHASE_Enter_Center) + M(PHASE_Enter_E_Entry_Roadsegment) + M(PHASE_Enter_N_Entry_Roadsegment) + M(PHASE_Enter_S_Entry_Roadsegment) + M(PHASE_Enter_W_Entry_Roadsegment) + M(PHASE_Reset_Came_From) + M(SPriority.S_Prio_Path) + M(WPriority.W_Prio_Path) = 1
```
These inviariants are not explainable.

> Which invariants did you expect? Which ones are surprising? Why?

I expected all the bounded invariants. But the last long invariants come suprising to me.

> Can you add a single place/transition/arc to the model that changes these invariants (for better or worse)? Your new model does not have to conform to the requirements.

A new petri net was created in: `petri_nets/intersection_new_invar.tapn`

We simply added a place in the `N_Entry_Roadsgment_Slack`. And as expected the invariant changed.

>         M(N_Entry_Roadsegment) + M(North.N_Entry_Roadsgment_Slack) = 2

## 4. TAPAAL query analysis

### 4.1 Boundedness

The whole petrinet is unbounded, this is because there are unbounded places such as the amount of clock ticks, the counter for how much cars we served, and the input and output queues.

To analyze boundedness of the things which had to be bounded ( the center and the roadsegments ) we created the following queries which both satisfy.

`(AG N_Entry_Roadsegment <= 1) and (AG E_Entry_Roadsegment <= 1) and (AG S_Entry_Roadsegment <= 1) and (AG W_Entry_Roadsegment <= 1) and (AG N_Exit_Roadsegment <= 1) and (AG E_Exit_Roadsegment <= 1) and (AG S_Exit_Roadsegment <= 1) and (AG W_Exit_Roadsegment <= 1)`

`AG Center <= 1`

This is expected, according to the requirements of the assignemnt. And also because we analyzed the P-invariants previously and these results align with that analyzation.

### 4.2 Deadlock

Deadlock is tested using this query.

`!(EG deadlock)` 

This property is satisfied, so there is no deadlock possible in our system.

The reason is because the architecture is carefully designed so. There is no possible way to form any kind of "traffic" to even make deadlock possible.

### 4.3 Liveness

We determined the liveness of leaving the center via the east exit.

`EF East.Enter_E_Exit_Roadsegment`

This query was verified.

To modify this we added an arrow from E_Exit_Roadsegment to Enter_E_Exit_Roadsegment. E_Exit_Roadsegment will only be filled by Enter_E_Exit_Roadsegment. Thus Enter_E_Exit_Roadsegment is in a livelock now. The above query now fails.

### 4.4 Fairness

My solution ensures fairness. As described in `1.3`. There is a priority token passed around. Each clock tick a certain direciton has priority. If the direction can't use this priority, we move on to the general phase. Where all the other directions can enter the center. This is chosen undeterministicly.

### 4.5 Safety

> Can two cars crash?

No two cars can never crash. Each roadsegment and the center is bounded to 1 car max.

You can prove this by looking at the p-invariants of the net which incorporate the roadsegments.

> Provide a trace in which the ships do crash.

As previously mentioned above, we can add a second token to any slack. This will make the roadsegment bounded to max 2 cars. We could then detect this event as a crash using arcs of weight 2.

# Roundabout
## 1. Petri Net Model
![roundabout](images/roundabout/Roundabout.png)
This Petri net models the roundabout fully as described in the assignment, including the additional semantics. It keeps a counter (buffer + storage places) that moves together with the car along the roundabout and increments every time the car moves on the center. When this counter reaches two, the corresponding car is blocked from moving further in the center and is thus forced to exit. This prevents the car from looping as well as from exiting the same direction that it entered from. 

The following diagram abstracts the petri net and demonstrates its structure in an intuitive manner:
![roundabout_diagram](images/roundabout/roundabout_diagram.png)
## 2. Simulation Trace
### Trace 1: 2 cars arrive from each direction in the first tick. No other cars arrive during the simulation.
The simulation trace of this scenario can be found in `/traces/roundabout_trace1.trc`. Let's describe what happens for each tick in this trace:
#### Tick 1
* 2 cars arrive from each direction (N, W, S, E) in input buffer `*_ARRIVE`
#### Tick 2
* First wave of cars go from their input buffer to their corresponding entry segment
#### Tick 3
* Each first-wave car goes from their entry segment to their roundabout segment
  * If the cars were modelled in a way that they must exit the opposite direction they came from, then a livelock would occur in the next tick. This is because every car would want to move further in the roundabout, but none are able to. This would not be a deadlock because the cars would still be given the option to enter an exit, and new cars would still be arriving, but they all would choose to not move, resulting in an indefinite loop of inactivity.
  * This is not the case here, because each car chooses their move on the roundabout randomly.
* Each second-wave car goes from their input buffer to their entry segment
#### Tick 4
* 3 first-wave cars choose to enter their nearest exit, except the eastern one
* Eastern car moves one step further in the roundabout (to NW)
  * Corresponding buffer incremented
* 3 second-wave cars enter the roundabout, one has to wait on the eastern car to move
#### Tick 5
* Buffer of eastern car flushed to storage (counter = 1)
* Exit segments of 3 cars cleared => cars served counter incremented thrice
* 3 second-wave cars enter exit
* Eastern car procedes to SW
  * Buffer incremented
* Last second-wave car enters the roundabout
#### Tick 6
* Storage of eastern car's previous position transferred to the buffer of car's current position
* Buffer of eastern car flushed to the corresponding storage
* Now its counter equals to two => cannot move further
* 3 second-wave cars cleared from exit => cars served = 6
* Eastern car moves to exit
  * Its storage is then dumped
* Last second-wave car moves to exit
#### Tick 7
* Both cars are cleared from exit => cars served = 8
#### Is there a livelock or a deadlock?
There is neither because each car moves randomly on the roundabout as instructed in the assignment. This means if there are cars in the system, then there will always be some productive activity. The only time a system is not productive during a tick is when all cars are on the roundabout and they all choose not to move, but this still would not be considered a livelock because eventually they would move, because of the randomness.
### Trace 2: One car arrives alternatingly from each direction until 8 cars have arrived. No other cars arrive during the simulation.
The simulation trace of this scenario can be found in `/traces/roundabout_trace2.trc`. Because this trace is longer than the first one, we will use the following format to describe each tick i:

```
TICK i:
STORAGE TRANSFERS (STORAGE -> BUFFER): When a car moves around the center, it has to transfer the previous counter to its current counter

FLUSH BUFFERS (BUFFER -> STORAGE): All the new work done with the counter (# tokens in buffer) is flushed to the storage

CLEAR EXIT SEGMENTS: Clearing the cars in the exit.

ENTER EXITS (CENTER -> EXIT): Entering the exit from the center.

CLEAR STORAGE: When a car enters an exit, the counter of that car needs to be cleared 

PROCEED CENTER: Moving further in the center.

INPUT->ENTRY: Entering the entry segment.

ENTRY->CENTER: Entering a roundabout/center segment from an entry segment.

CARS ARRIVED: The phase where cars arrive at the input.
```

Now we will describe the second trace using the format:
#### TICK 1
CARS ARRIVED: N  

#### TICK 2
INPUT->ENTRY: N  
CARS ARRIVED: W  

#### TICK 3
INPUT->ENTRY: E, W  
ENTRY->CENTER: N  
CARS ARRIVED: S  

#### TICK 4
ENTER EXITS (CENTER -> EXIT): W  
INPUT->ENTRY: E, S  
ENTRY->CENTER: W  
CARS ARRIVED: E  

#### TICK 5
CLEAR EXIT SEGMENTS: W  
ENTER EXITS (CENTER -> EXIT): S  
PROCEED CENTER: PROCEED_CENTER_T  
INPUT->ENTRY: E  
ENTRY->CENTER: S  
CARS ARRIVED: N  

#### TICK 6
CLEAR EXIT SEGMENTS: S  
ENTER EXITS (CENTER -> EXIT): E  
INPUT->ENTRY: N  
ENTRY->CENTER: E  
CARS ARRIVED: W  

#### TICK 7
CLEAR EXIT SEGMENTS: E  
ENTER EXITS (CENTER -> EXIT): N  
INPUT->ENTRY: E, W  
ENTRY->CENTER: N  
CARS ARRIVED: S  

#### TICK 8
CLEAR EXIT SEGMENTS: N  
ENTER EXITS (CENTER -> EXIT): W  
INPUT->ENTRY: E, S  
ENTRY->CENTER: W  
CARS ARRIVED: E  

#### TICK 9
CLEAR EXIT SEGMENTS: W  
ENTER EXITS (CENTER -> EXIT): S  
PROCEED CENTER: PROCEED_CENTER_T  
INPUT->ENTRY: E  
ENTRY->CENTER: S  
#### TICK 10
CLEAR EXIT SEGMENTS: S  
ENTRY->CENTER: E  
#### TICK 11
PROCEED CENTER: NW, NE  
#### TICK 12
STORAGE TRANSFERS (STORAGE -> BUFFER): N, E  
FLUSH BUFFERS (BUFFER -> STORAGE): NE, NW  
PROCEED CENTER: SW, NW  
#### TICK 13
STORAGE TRANSFERS (STORAGE -> BUFFER): N, W  
FLUSH BUFFERS (BUFFER -> STORAGE): NW, NW, SW, SW  
ENTER EXITS (CENTER -> EXIT): S, W  
CLEAR STORAGE: NW, NW, SW, SW  
PROCEED CENTER: PROCEED_CENTER_T  
#### TICK 14
CLEAR EXIT SEGMENTS: S, W  
#### Is there a livelock or a deadlock?
There is neither again. Because the cars choose how to move randomly, and the entry and exit parts are deterministic, there will never be a livelock or a deadlock.

## 3.1 Reachability + Coverability Analysis
### Argue why your solution would (not) produce an infinite reachability graph.
It would definitely produce an infinite reachability graph because:
1. The amount of ticks is not restricted, which means the simulation can go on forever
2. The amount of cars that may arrive at the input in one tick is unbounded, which means we can keep firing the `[DIRECTION]_ARRIVE` transition for any direction infinitely.

### Can you add/remove one/multiple place(s)/transition(s)/arc(s) such that the reachability graph becomes finite if it was infinite (or vice-versa)?
In order to produce a finite reachability graph, a representative variant of the model was created by restricting the amount of cars that can arrive at one input in one tick to a constant `CARS_ARRIVAL_MAX` as well as the number of the ticks possible to `LAST_TICK`.  This was done by using an inhibitor arc on the transition of start phase as well as inhibitor arcs for each `*_ARRIVE` transition.

Doing only this produced reachability graphs that were finite but extremely large (~5000 nodes for 3 ticks) and thus unreadable. This was because the order in which cars could arrive at the input was nondeterministic. Therefore, we made it deterministic by turning the one phase `CARS_ARRIVE` into 4 phases `CARS_ARRIVE_[DIRECTION]`.

The representative variant can be found in `petri_nets/roundabout.tapn`, while the original is in `petri_nets/roundabout_components.tapn`.

### Generate the reachability graph and discuss any patterns you identify.
Unfortunately, the reachability graph is extremely large (4 ticks, ~10K nodes) the moment we increase the number of ticks to the point where cars have arrived at the center and are able to move around nondeterministically. Due to this, it is very difficult to analyze the reachability graph.

Here, for instance is a reachability graph for petri net that can simulate for 1 tick:
![roundabout_r_ticks1](images/roundabout/roundabout_R_ticks1_graph.png)

And this with 2 ticks:
![roundabout_r_ticks2](images/roundabout/roundabout_R_ticks2_graph.png)

Let's zoom in on a pattern ![pattern_reachability](images/roundabout/roundabout_reachability.png)

We can see that there is a deterministic path of states until the car arrivals, where the tree branches off. That is because now there is a choice of whether cars arrive or not.

This branching off pattern happens also when the car chooses to move in the roundabout, do nothing, or enter an exit because of nondeterminism.

### Generate the coverability graph and discuss any patterns you identify.
Attempting to generate the coverability graph on the unbounded petri net (without components) `petri_nets/roundabout_unbounded.tapn` will lead to the algorithm terminating prematurely. This is presumably because it would keep either generating the coverability graph infinitely (which isn't supposed to happen) or the size of the Petri net simply extremely large that the graph itself also is.

Here is a coverability graph limiting the number of iterations to 500:
![roundabout_r_ticks2](images/roundabout/roundabout_C500_graph.png)

Now, looking at the table of markings located at `output/roundabout_C500_table.csv`, the following places have `ω`:
* `TICKS`, since it can be simulated forever
* `[DIRECTION]_INPUT`, since input is unbounded by definition
* Apparently, `CENTER_NE` gets `1` at state `S108` then immediately to `ω` at state `S109`, which doesn't make sense because reproducing the trace does not result in this at all, indicating most likely a bug in the coverability algorithm.
  * This is an example, because there are much more places that get this that shouldn't.
## 3.2 Invariant analysis
### Generate the P-invariants (place-invariants) for the model and explain what they mean in terms of each system's dynamics.
In general sense, a P-invariant of form $`M(x_1) + M(x_2) + ... + M(x_k) = n`$ means that for the sub-system containing places $`x_1, x_2, ..., x_k`$ and their connected transitions, the number of tokens will always amount to $`n`$.

Generating the P-invariants for the roundabout Petri net, using the `--invariants` flag produces the following output:
```
P-Invariants:
        M(REPRESENTATIVE.N_EXITCHECK) + M(REPRESENTATIVE.N_EXITSEGMENT) = 1
        M(REPRESENTATIVE.E_ENTRYCHECK) + M(REPRESENTATIVE.E_ENTRYSEGMENT) = 1
        M(REPRESENTATIVE.S_EXITCHECK) + M(REPRESENTATIVE.S_EXITSEGMENT) = 1
        M(REPRESENTATIVE.N_ENTRYCHECK) + M(REPRESENTATIVE.N_ENTRYSEGMENT) = 1
        M(REPRESENTATIVE.W_ENTRYCHECK) + M(REPRESENTATIVE.W_ENTRYSEGMENT) = 1
        M(REPRESENTATIVE.BEGIN_ENTRY_CHECK) + M(REPRESENTATIVE.BEGIN_INPUT_CHECK) + M(REPRESENTATIVE.CARS_ARRIVE_E) + M(REPRESENTATIVE.CARS_ARRIVE_N) + M(REPRESENTATIVE.CARS_ARRIVE_S) + M(REPRESENTATIVE.CARS_ARRIVE_W) + M(REPRESENTATIVE.CENTER_E_ENTER) + M(REPRESENTATIVE.CENTER_N_ENTER) + M(REPRESENTATIVE.CENTER_S_ENTER) + M(REPRESENTATIVE.CENTER_W_ENTER) + M(REPRESENTATIVE.CHECK_CENTER_E) + M(REPRESENTATIVE.CHECK_CENTER_S) + M(REPRESENTATIVE.CHECK_CENTER_W) + M(REPRESENTATIVE.CHECK_EXIT_E) + M(REPRESENTATIVE.CHECK_EXIT_N) + M(REPRESENTATIVE.CHECK_EXIT_S) + M(REPRESENTATIVE.CHECK_EXIT_W) + M(REPRESENTATIVE.CHECK_INPUT_E) + M(REPRESENTATIVE.CHECK_INPUT_S) + M(REPRESENTATIVE.CHECK_INPUT_W) + M(REPRESENTATIVE.CHECK_ISMOVED_DOWN) + M(REPRESENTATIVE.CHECK_ISMOVED_LEFT) + M(REPRESENTATIVE.CHECK_ISMOVED_RIGHT) + M(REPRESENTATIVE.CHECK_ISMOVED_TOP) + M(REPRESENTATIVE.CLEAR_CENTER_CONTROL) + M(REPRESENTATIVE.CLEAR_EXIT_SEGMENTS) + M(REPRESENTATIVE.CLEAR_NESTORAGE) + M(REPRESENTATIVE.CLEAR_NWSTORAGE) + M(REPRESENTATIVE.CLEAR_SESTORAGE) + M(REPRESENTATIVE.CLEAR_SWSTORAGE) + M(REPRESENTATIVE.END_ENTRY_CHECK) + M(REPRESENTATIVE.END_INPUT_CHECK) + M(REPRESENTATIVE.ENTER_EXITS) + M(REPRESENTATIVE.FLUSH_BUFFERS) + M(REPRESENTATIVE.INPUT_E_MOVE) + M(REPRESENTATIVE.INPUT_N_ADD) + M(REPRESENTATIVE.INPUT_S_MOVE) + M(REPRESENTATIVE.INPUT_W_MOVE) + M(REPRESENTATIVE.PROCEED_CENTER) + M(REPRESENTATIVE.START_PHASE) + M(REPRESENTATIVE.TRANSFER_DOWN) + M(REPRESENTATIVE.TRANSFER_LEFT) + M(REPRESENTATIVE.TRANSFER_RIGHT) + M(REPRESENTATIVE.TRANSFER_TOP) = 1
        M(REPRESENTATIVE.E_EXITCHECK) + M(REPRESENTATIVE.E_EXITSEGMENT) = 1
        M(REPRESENTATIVE.W_EXITCHECK) + M(REPRESENTATIVE.W_EXITSEGMENT) = 1
        M(REPRESENTATIVE.S_ENTRYCHECK) + M(REPRESENTATIVE.S_ENTRYSEGMENT) = 1
```
Each P-invariant essentially represents one of the three things:
1. The entry segment with its corresponding `[DIRECTION]_ENTRYCHECK` place have exactly one token at all times
2. The exit segment with its corresponding `[DIRECTION]_EXITCHECK` place have exactly one token at all times
3. All of the places that make up the clock, except `TICKS`, have exactly one token at all times
### Which invariants did you expect? Which ones are surprising? Why?
Each P-invariant was very much expected. The clock, excluding the `TICKS` place, will have exactly one token that repeatedly goes through the phases. Additionally, there is always exactly one token for each entry and exit segment, because the `[DIRECTION]_EXITCHECK` and `[DIRECTION]_ENTRYCHECK` places start with one token and are connected in a way that they lose it when a car enters the segment, and gain it back when they leave.

In fact, this implies that the requirement for the entry and exit segments to be able to host at most one car at a time, is provably enforced by the Petri net.
### Can you add a single place/transition/arc to the model that changes these invariants (for better or worse)? Your new model does not have to conform to the requirements.
One can add an arc from a transition to a place in the P-variant that would generate an extra token, which would result in it not being a P-variant anymore. For example, adding an arc from `ENTER_CENTER_T` to `BEGIN_INPUT_CHECK` would make the clock no longer a P-invariant. 


## 4. Use queries in TAPAAL to analyze the following aspects of each system and compare them:
### Boundedness
#### You may use the "Check Boundedness" feature in the Query modal to analyze the model's boundedness.
The original Petri net is by definition unbounded because of the `[DIRECTION]_INPUT` places and `TICKS` that are unbounded. 

On the other hand, the representative variant where we have restricted these places, is bounded. One can confirm this with the `Check boundedness` feature. The following is a table showing the amount of extra tokens needed for the corresponding number of allowed ticks (initial #tokens = 9, `CARS_ARRIVAL_MAX`=1):

| Ticks | Extra # tokens | Boundedness |
|-------|----------------|-------------|
| 1     | 5              | 14          |
| 2     | 6              | 15          |
| 3     | 11             | 20          |
| 4     | 15             | 24          |
| 5     | 20             | 29          |
| 6     | 25             | 34          |

The number of extra tokens needed makes sense. For instance, the extra 5 tokens for 1 tick of simulation are:
* 1 token for `TICKS` place
* 4 tokens representing 4 cars that arrived in first tick at the input

Furthermore, one can also increase the `CARS_ARRIVAL_MAX` constant and see that it is still bounded. For instance, if there can be 4 ticks, 4 cars arriving in a single input and tick, then the Petri net is 32-bounded.

We have checked for boundedness for a sufficient number of ticks, because at that point the cars are able to roam in the center as well as exit. Thus, it is safe to say as long the two places of discussion are bounded by finite constants, the Petri net itself will also be bounded.

In fact, after thorough manual analysis of the boundedness of the Petri net, we have found the exact formula for $`n`$ when the net is n-bounded for any chosen `LAST_TICK` and `CARS_ARIVAL_MAX` constant. We can define the upper bound of the total number of tokens for $`\text{LAST_TICK}=t`$, and $`\text{CARS_ARRIVAL_MAX}=c`$, as:

$`n(t)=\#\text{inputs}+\#\text{entry_cars}+\#\text{exit_cars}+\#\text{center_cars}`$
$`+ \text{total_counter_values} + \text{phase}+\#\text{ticks}+\#\text{cars_served}-\text{car_in_exit}`$ 

Now let's go over the upper bounds behind each variable:
* $`\#\text{inputs} = 4c`$
  * For each input buffer there can be max. $`c`$ tokens at a time
* $`\#\text{entry_cars}=4`$
  * We already know that it is a P-invariant that there is always a single token there for each of the four entry parts
* $`\#\text{exit_cars}=4`$
  * We already know that it is a P-invariant that there is always a single token there for each of the four exit parts
* $`\#\text{center_cars}=4`$ if $`t\geq 3, 0`$  otherwise
* $`\text{total_counter_values}=8`$ if $`t\geq 5, 4`$ if $`t\geq 4, 0`$ otherwise
  * The total value of the counter cannot go past 2 for any car because of the loop additional constraint/semantic
* $`\text{phase}=1`$
  * This is one of the previously shown P-invariants
* $`\#\text{ticks}=t`$
* $`\#\text{cars_served}=4(t-5)`$  if $`t\geq 5, 0`$  otherwise
* $`\text{car_in_exit}=1`$ if  $`t\geq 4, 0`$  otherwise
  * This is important, because after all the four cars enter their roundabout segments (from t = 4), they are not able to move further and increment their counters, unless a single car chooses to enter an exit.

The formula can be simplified into the following, and verified for any of the table entries:

$`\#\text{center_cars}+\text{total_counter_values}+\#\text{cars_served}`$
$`+4c+t+9-\text{car_in_exit}`$

#### Is the result what you expected? Why (not)?
It is definitely what was expected, the only sources of infinite tokens is the clock and the arriving cars. Restricting the two bounds the Petri net as already discussed.
#### Use one or multiple queries to check the boundedness of your net.
To prove further our derived equation for boundedness, we shall use queries to verify that the variables that are not part of the P-invariants, are also bounded. The query we used is form: $`\forall \square \text{place} \leq x`$ or `AG place <= n`, where place is the place we want to check and n is the boundedness we want to check the place for.
* Inputs
  * $`\forall \square \text{DIRECTION_INPUT} \leq c`$, where $`c`$ is `CARS_ARRIVAL_MAX` global constant in TAPAAL
* Center
  * $`\forall \square \text{CENTER_DIRECTION} \leq 1`$
* Counters & center control
  * $`\forall \square \text{BUFFER_DIRECTION} \leq 2`$
  * $`\forall \square \text{STORAGE_DIRECTION} \leq 2`$
  * $`\forall \square \text{CENTER_DIRECTION_CONTROL} \leq 1`$
* Cars served
  * $`\forall \square (t \geq 5 \implies \text{CARS_SERVED} \leq 4(t-5))`$, where $`c`$ is `CARS_ARRIVAL_MAX` global constant in TAPAAL
  * $`\forall \square (t < 5 \implies \text{CARS_SERVED} = 0)`$

### Deadlock
#### Use a query to find whether or not there is a deadlock in your net.
The following query checks whether there exists a path that eventually causes deadlock:
$`\exists \lozenge \text{deadlock}`$, or `EF deadlock`

#### If there is a deadlock, describe how you can modify your net to make it deadlock-free.
For the modified Petri net that produces a finite reachability graph, there is only a deadlock at the end of the last tick. In fact, every path in the net leads to an eventual deadlock at the end of the last tick. We can actually check this with this query: $`\forall \lozenge \text{deadlock}`$, or `AF deadlock` which will say that the property is satisfied.
#### Can you identify this deadlock in the Reachablity/Coverability graph?
Yes, in `images/roundabout/roundabout_R_ticks1_graph.png` one can see that `END_TICKS` is the very last transition fired.
#### If there is no deadlock, describe why there is no deadlock. 
Running the query on the original Petri net will never finish because it cannot find a path that causes deadlock, since the ticks are unbounded. 

The reason there is no deadlock is because the entire roundabout works like a queue. First, it clears the exit. Then it proceeds with the center. Lastly, it clears the entry segment and then allows the input buffer to enter the entry. 
### Liveness
#### Pick interesting transitions in your net and determine their liveness using queries.
* Every transition part of the clock is L4-live and L2-live, because it can be fired at least once for every possible state but also $`k`$ times, where $`k`$ is the number of ticks. If the transition is unbounded (removing inhibitor arc between `TICKS` and `CHECK_ISMOVED`) then they are also L3-live. In fact, this is true for each transition in the Petri net.
  * Let's pick `END_TICK` transition to test the query for L4-liveness in the representative variant: $`\forall \square (\exists \lozenge \text{END_TICK})`$ or `AG EF END_TICK`
    * It checks whether from each reachable marking, there exists a path to a where `END_TICK` will eventually be enabled.
    * The query can be found named `END_TICK is L4-live`
* There is not a single transition that is L0-live (dead), otherwise it would be redundant.
  * This would require making a query $`\neg \exists \lozenge \text{T}`$ or `NOT EF T` for a transition T
    * In the `roundabout.tapn` file we use `TO_NW` as an example for this in query `TO_NW is not L0-live`
#### Can you add a single place/transition/arc to alter this result?
Yes. For instance, one can add an inhibitor arc from `TICKS` to any of the transitions to make that transition not L3-live anymore in the original, `roundabout_components.tapn` net.
### Fairness
#### Argue convincingly that you've implemented fairness.
Fairness, as defined in the assignment (cars can move max 1 step in every tick), is successfully implemented. For the model to not be fair, there needs to be an instance where a car moves more than a single step in one clock tick.

Verifying this fully with a query is very difficult not only because it would take significant searching of paths but also formulating the query itself would be very time-consuming. We will therefore explain how a car cannot possibly move more than once times in a single clock tick.

Let's start with the fact that it is a known P-invariant that the entire clock always has a single token in total. We also know that each phase place does a distinct action of its own. The phases themselves are ordered from the end to the beginning, meaning we will first clear the exits, then let cars enter exits, clear the center, then the entries, and finally the inputs. 

Knowing this, for a car to move more than once in a single tick for the deterministic phases (clearing inputs, entries, exits), say, a car goes from the input to the entry, then to the center in one tick, a second token needs to be created in the clock. However, we know this isn't true because of the P-invariant, which proves that the deterministic phases never happen more than once.

The nondeterministic phases, namely when cars are given the choice to move around the center or from the center to the exit, also happen at most once. The movement around the center is enforced using `CENTER_[DIRECTION]_CONTROL` places. Whenever car moves further there, the `TO_[DIRECTION]` transition is fired, which transfers the token that represents the car to the next segment but also generates a single token to its corresponding control place. This control place blocks the next `TO_[DIRECTION]` transition from being fired by being connected to it with an inhibitor arc. As for entering the exits, this phase happens before `PROCEED_CENTER` phase, and knowing the P-invariant we know that a car won't move in the center and then to an exit in a single tick.
### Safety
#### Can two cars crash?
It is not possible that cars can crash, i.e a segment containing more than one token. Firstly, the P-invariants show that it is simply impossible for exit and entry segments to have more than one token. As for the center, there are inhibitor arcs between `CENTER_[DIRECTION]` and connected transitions `TO_[DIRECTION]` which also disallow the transition from firing if the roundabout segment is occupied.
##### Can you find an acceptable initial marking such that there is a collision?
Yes, an example of this can be found in `/petri_net/roundabout_initialmarking_collision.tapn`, where two cars collide in `CENTER_NE` at the first tick. However this can never be reproduced in the original or representative Petri net.
##### Can you find a way to add/remove one transition/place/arc such that there is a possibility for crashes?
Yes, removing the inhibitor arcs between `CENTER_[DIRECTION]` and `TO_[DIRECTION]` allow for cars to collide with each other on the roundabout segments. Such a Petri net can be found in `/petri_nets/roundabout_cancrash.tapn`. A trace found in `/traces/roundabout_collision.trc` shows how in that Petri net, two cars enter the roundabout from different directions and then the northern one crashes with the western one.