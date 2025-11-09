# Assignment 3

*Authors: Arne De Peuter, Patryk Pilichowski*

---

# Intersection

# Roundabout
## 1. Petri Net Model
![roundabout](output/Roundabout.png)
This Petri net models the roundabout fully as described in the assignment, including the additional semantics. It keeps a counter (buffer + storage places) that moves together with the car along the roundabout and increments every time the car moves on the center. When this counter reaches two, the corresponding car is blocked from moving further in the center and is thus forced to exit. This prevents the car from looping as well as from exiting the same direction that it entered from. 

The following diagram abstracts the petri net and demonstrates its structure in an intuitive manner:
![roundabout_diagram](output/roundabout_diagram.png)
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

## 3. Preliminary analysis
### Argue why your solution would (not) produce an infinite reachability graph.
It would definitely produce an infinite reachability graph because:
1. The amount of ticks is not restricted, which means the simulation can go on forever
2. The amount of cars that may arrive at the input in one tick is unbounded, which means we can keep firing the `*_ARRIVE` transition for any direction infinitely.

### Can you add/remove one/multiple place(s)/transition(s)/arc(s) such that the reachability graph becomes finite if it was infinite (or vice-versa)?
In order to produce a finite reachability graph, a representative variant of the model was created by restricting the amount of cars that can arrive at the input in one tick as well as the number of the ticks possible. 

This was done by using an inhibitor arc on the transition of start phase as well as inhibitor arcs for each `*_ARRIVE` transition, setting weight as 2 for each of them, thus limiting the simulation to just two ticks and to two cars arriving in one tick. 

The representative variant can be found in `petri_nets/roundabout.tapn`, while the original is in `petri_nets/roundabout_components.tapn`.

### Generate the reachability graph and discuss any patterns you identify.
