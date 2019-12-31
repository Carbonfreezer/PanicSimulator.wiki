# Overview

Most panic / crowd simulation models rely on some kind of particle simulator. In order to validate the result of those simulators they are usually compared against the replication capabilty of certain known laws. This simulator relies purely on a constructed partial differential equation, that explcitely incoporates those laws.

This program here runs almost exclusively on the GPU.

The most compute intensive part of solving this equation is a sub part that solves the Eikonal equation. For a simulation area of 144m * 144m this can be dones with this code under 5 milli seconds. 

# Log
### 31.12.2019
The eikonal equation solver is working. Here are some demo images.

These are typical test cases for the eikonal equation solver.
[[Images/IconalTest1.bmp]] 
[[Images/IconalTest2.bmp]]

A more interesting image:
[[Images/IconalComplex.bmp]]

The concept of velocity (magnitude) depending on peoples density is implemented. Observable is a sharp fall off, after a certain density has been reached. The density decreases radially linearly here.
[[images/Velocity.png]]

Adding the consequences to the situation mentioned above yields:
[[images/IconalVelocity.png]]



I have also run the solver through the CUDA profiler. I need around 50 iterations for the zig zag problem on RunIconalGodunov. If anyone has an idea of how to get rid of the MIO pipeline stalls it would be greatly appreciated.
[[Images/report.png]]



 
