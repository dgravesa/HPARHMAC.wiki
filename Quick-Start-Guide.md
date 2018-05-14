This is a quick start guide to using the `HMACTool` binary.

#### Building the HMACTool

For systems with MPI and Boost libraries available, the tool can typically be built using the Makefile as is -- just run `make`. Boost libraries are used for output directory checks; in cases where a specified output directory does not exist, the tool attempts to create the output directory if Boost is available. MPI is needed for multicore or distributed processing. However, in cases where MPI is not available or a single CPU core is used, the runtime will still be improved over the original implementation by specifying a minimum partition size for recursive partitioning.

To build **HMACTool** without Boost or MPI, *comment out* the respective line at the top of the Makefile (i.e. `# with_boost = true`).

**Note**: setting the value to *false* does not work because the check is if `with_boost` is set -- *true* or *false* doesn't matter in this case.

In this example, I am building without Boost or MPI. Your build should look similar:
```
ubuntu@hostname:~/HPARHMAC$ make
c++ -c src/HMAC.cpp -I./inc -O2 --std=c++0x -o lib/HMAC.opp
c++ -c src/HMACTool.cpp -I./inc -O2 --std=c++0x -o lib/HMACTool.opp
c++ lib/HMAC.opp lib/HMACTool.opp  -o bin/HMACTool
```

#### Input data format

Currently, the required data input format is limited to either a text file or CSV with one coordinate per line. Some examples are shown in the `tests` directory.

#### Output data format

Output files are named based on their level in the hierarchy, starting with **level-1.txt**. The output files generated consist of a one-line header, followed by the modes (one per line), followed by the cluster membership indices (one per line). The header is of the following format:
```
<num_modes> <num_coords> <num_fields>
```
The modes are listed in index order, where the top mode line is considered mode 0. The membership indices of coordinates index into this list of modes. Coordinates that map to the same mode are considered to be in the same cluster.

Additionally, some useful information is printed out during runtime by default. This information prints the number of modes at each level and prints the mode values and cluster size for levels with 10 clusters or fewer. To silence this output, use the `--quiet` option. To add additional information at startup, use the `--verbose` option.

*The remainder of this section gets into technical details in case the function calls want to be used directly.*

In the function call itself, the clustering result is returned as an STL map with modes as keys and membership lists as the values. This is contained in a tree-like structure instead of a hash table because the exact values of modes are not guaranteed with the iterative algorithm, only approximate. When lookup occurs, a lower and upper bound range is found in this tree, and then that range is searched linearly for a matching proximity. This structure may be converted to modes and indices -- like the output file format -- using the `Clusters2ModesAndIndices` function.