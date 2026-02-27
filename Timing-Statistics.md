## Overview of LIS

The central part of the LIS software system is the LIS core that 
controls program execution. 
The LIS core is a model control and I/O system 
(consisting of a number of subroutines, modules written in Fortran 90) 
that drives multiple offline one-dimensional LSMs. 
The one-dimensional LSMs apply the governing equations of the physical 
processes of the soil-vegetation-snowpack medium. 
These land surface models aim to characterize the transfer of mass, 
energy, and momentum between a vegetated surface and the atmosphere. 
When there are multiple vegetation types inside a grid box, the grid box
is further divided into “__tiles__”, with each tile representing a 
specific vegetation type within the grid box, in order to simulate 
sub-grid scale variability.

The execution of the LIS core starts with reading in the user 
specifications, including the modeling domain, spatial resolution, 
duration of the run, etc. 
This is followed by the reading and computing of model parameters. 
The time loop begins and forcing data is read, time/space interpolation 
is computed and modified as necessary. 
Forcing data is used to specify the boundary conditions to the
land surface model. 
The LIS core applies time/space interpolation to convert the 
forcing data to the appropriate resolution required by the model. 
The selected model is run for a vector of “__tiles__” and
output (HISTORY) and restart files are written at the specified output intervals.


## Model settings


- Retrospective simulation running the NoahMP 4.0.1 LSM over the CONUS domain at 1km resolution (24.995 to 52.995 latitude, and −125.995 to −66.995 longitude), which contains 11, 782, 319 land grid-cells.
- Driven by the MERRA2 meteorological forcing sources.
- Do a one-day run with initial conditions on February 1, 2026, calling the LSM every 15 minutes and writing instantaneous outputs every hour.
- Generate instantaneous outputs for two (2) fields:
   - `Soil moisture content` (has 4 bins/levels)
   - `Latent heat flux`
   - `Snow depth`

We can assume that the code produces six (6) two-dimensional arrays.

## Timing statistics

We measure the times it took to run the entire code (model integration, writing 24 HISTORY files) for various processor decompositions.
At run time, the user needs to set:
- __nx__: number of processors along longitudes.
- __ny__: number of processors along latitudes.

The total number of processors used in each experiment is $nx \times ny$.
Here, we use only one __discover__ node for each run.

|   nx  |   ny  | $nx \times ny$ | Time (s) | Max Real Mem Used (G) |
| :---: | :---:  | :---: | :---: | :---: |
| 4  | 5 | 20 | 589   | 146.49 |
| 5  | 4 | 20 | 602   | 146.52 |
| 8  | 8 | 64 | 333 | 111.87 |
| 8  | 10 |  80 | 308  | 124.01 |
| 10  | 8 |  80 | 319  | 127.51 |
| 8  | 12 |  96 | 290 | 94.44 |
| 12  | 8 | 96 | 271 | 90.65 |
| 10  | 10 | 100 | 270  | 93.74 |

## Observations

The section of the LIS code involved in calculations is embarrassedly 
parallel and can scale up to thousands of processors. 
The model produces a unique HISTORY 
(model outputs to be used for later analysis) 
collection at any frequency (specified by the user at run time). 
All the processes send their data to the root process which then 
writes out the global data to the disk.
This output framework is simple and works very well with the model at 
low resolution and for small file sizes.
Among its limitations, it becomes slow with large number of processes 
(due to communications) or bigger data sizes.
This causes expensive I/O and communication overhead for high resolution
experiments.
__We have observed, as the number of processor increases, 
the time to create HISTORY could be several order of magnitude 
greater than the time for computations.__

The main challenge in the output procedure is that the root processor 
is in charge of gathering the data from all the other processors and 
writing data into disc (while all the other
processors are waiting for the next set of calculations). 
It is not possible to scale or speed up this
procedure in a distributed environment.