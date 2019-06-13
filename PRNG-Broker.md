# Description

The PRNG-Broker is a middle layer between the application code, e.g., a Monte Carlo simulation, and specialised PRNG libraries. It efficiently manages parallel PRN requests to external PRNG libraries, adequately using the computational resources available in multicore, manycore, and GPU devices. This efficient management of PRN generation focus on improving the performance of parallel compute-bound applications, but also provides a significant benefit for both sequential and memory-bound codes.

The key features of the current PRNG-Broker are summarised as follows:
* select and use a PRNG and associated number distribution per consumer thread, to fill in advance a thread-private dual-buffer with a batch of PRNs, for each consumer thread;
* supply a simple and intuitive API in C++ to hide from the programmer the complexities of the parallel broker;
* easy replacement of requests to a PRNG library in the user code by the PRNG-Broker: simply change the instantiation of the PRNG library class;
* supported generators: statistically tested sequential and parallel implementations of a LCG subset and Mersenne Twister, available in the ROOT, MKL, PCG, STL, and cuRAND libraries; more PRNGs can be easily added;
* supported distributions of generated PRNs: uniform and Gaussian;
* implemented PRNG parallelisation strategies: parameterization and block splitting;
* strategy to hide the overhead of the PRN generation and the memory transfer on PRNG accelerators connected through PCI-Express and Ethernet: a thread-private dual-buffer PRN storage to reduce the applications waiting time for PRNs;
* adequate use of the available parallel computing resources in multicore and manycore servers (as well as using additional servers for PRN generation), and manycore and GPU accelerator devices.

# Installation

# API

# A Small Example