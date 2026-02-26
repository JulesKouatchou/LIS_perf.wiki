## Model settings


- Retrospective simulation running the NoahMP 4.0.1 LSM over the CONUS domain at 1km resolution (24.995 to 52.995 latitude, and −125.995 to −66.995 longitude), which contains 11, 782, 319 land grid-cells.
- Driven by the MERRA2 meteorological forcing sources.
- Do a one-day run with initial conditions on February 1, 2026, calling the LSM every 15 minutes and writing instantaneous outputs every hour.
- Generate instantaneous outputs for four (4) variables:
   - `soil moisture content` (has 4 bins/levels)
   - `soil temperature` (has 4 bins/levels) 
   - `average layer fraction of liquid moisture` (has 4 bins/levels) 
   - `soil type`

We can assume that the code produces thirteen (13) two-dimensional arrays.

## Timing statistics

We measure the times it took to run the entire code (model integration, writing 24 HISTORY files, writing the RESTART file) for various processor decompositions.
At run time, the user needs to set:
- __nx__: number of processors along longitudes.
- __ny__: number of processors along latitudes.

The total number of processors used in each experiment is $nx \times ny$.
Here, we use only one __discover__ node for each run.

|   nx  |   ny  | Time (s) |
| :---: | :---:  | ---: |
| 4  | 5 | 804   | 
| 5  | 4 | 818   | 
| 5  | 8 |    | 
| 8  | 5 |    | 
| 4  | 10 |    | 
| 10  | 4 |    | 
| 8  | 10 |  504  | 
| 10  | 8 |  503  | 
| 10  | 10 | 482   | 



