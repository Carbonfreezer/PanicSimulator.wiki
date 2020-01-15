# Overview

Most panic / crowd simulation models rely on some kind of particle simulator. In order to validate the result of those simulators they are usually compared against the replication capabilty of certain known laws. This simulator relies purely on a constructed partial differential equation, that explcitely incoporates those laws.

This program here runs almost exclusively on the GPU.

The most compute intensive part of solving this equation is a sub part that solves the Eikonal equation. For a simulation area of 144m * 144m this can be dones with this code under 5 milli seconds. 

# Log
* The eikonal equation solver is working. [[Log 31.12.2019]]
* The numerics seem to be stable [[Log 08.01.2020]]
* Beginning of serious testing [[Log 15.01.2020]]
 
