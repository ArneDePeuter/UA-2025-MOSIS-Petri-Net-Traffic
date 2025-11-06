# Assignment 3

*Authors: Arne De Peuter, Patryk Pilichowski*

---

# Intersection

# Roundabout
## 1. Petri Net Model
![roundabout](output/Roundabout.png)
This Petri net models the roundabout fully as described in the assignment, including the additional semantics. It keeps a counter (buffer + storage places) that moves together with the car along the roundabout and increments every time the car moves on the center. When this counter reaches two, the corresponding car is blocked from moving further in the center and is thus forced to exit. This prevents the car from looping as well as from exiting the same direction that it entered from. 

The following diagram depicts the petri net in an abstract, intuitive format:
![roundabout_diagram](output/roundabout_diagram.png)
## 2. Simulation Trace
