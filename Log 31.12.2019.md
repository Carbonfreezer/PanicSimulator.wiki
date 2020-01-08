# Log 31.12.2019
The eikonal equation solver is working. Here are some demo images.

These are typical test cases for the eikonal equation solver.
[[Images/IconalTest1.bmp]] 
[[Images/IconalTest2.bmp]]

A more interesting image:
[[Images/IconalComplex.bmp]]

The concept of velocity (magnitude) depending on peoples density is implemented. Observable is a sharp fall off, after a certain density has been reached. The density decreases radially linearly here.
[[Images/Velocity.png]]

Adding the consequences to the situation mentioned above yields:
[[Images/IconalVelocity.png]]



I have also run the solver through the CUDA profiler. I need around 50 iterations for the zig zag problem on RunIconalGodunov. If anyone has an idea of how to get rid of the MIO pipeline stalls it would be greatly appreciated.
[[Images/report.png]]


 
