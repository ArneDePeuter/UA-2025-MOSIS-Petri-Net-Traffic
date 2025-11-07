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
The simulation trace of this scenario can be found in `/traces/roundabout_trace2.trc`.
#### Is there a livelock or a deadlock?
