Here we will document the existing codebase and relate it back to the original TensoRF paper.

### Paper Discussion

### Code structure

### Code profiling
These two following profiling reports were generated with the built-in python profiler cProfiler and [gprof2dot](https://github.com/jrfonseca/gprof2dot) for the graph visualizations.

Training on the nerf-synthetic lego dataset for 3000 iterations then rendering 200 new frames.
![output](https://user-images.githubusercontent.com/49171429/192422974-0cde614e-343d-4a2e-9146-ca97956a12d7.png)

Training on the nerf-synthetic lego dataset for 3000 iterations with GPU synchronization 
![trainoutputblocking](https://user-images.githubusercontent.com/49171429/192422963-27bfa052-adf0-463b-8542-e4772c0cdc55.png)
