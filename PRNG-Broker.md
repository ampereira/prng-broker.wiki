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

The PRNG-Broker interfaces with a set of libraries to use efficient and statistically tested implementations of PRNGs and distribution transformations for various computing devices. These libraries are linked to PRNG-Broker during the installation process to use multicore, manycore, and GPU devices. Currently, PRNG-Broker supports a set of PRNG implementations, based on the Mersenne Twister algorithm, from ROOT, Intel MKL, GNU STL, PCG (for other generators than Mersenne Twister) and NVidia cuRAND.

The PRNG algorithm and implementation is identified as follows:
* **TRandom**: uses the Mersenne Twister implementation available in the ROOT library. 
* **MKL**: uses the Mersenne Twister implementation available at MKL to generate a single value at a time to fill the buffers; if a Gaussian distribution is required this implementation uses the Box-Muller algorithm; MKL transparently provides multiple PRN streams to be used in a parallel multithreaded environment; not computationally efficient and only provided for compatibility with older MKL versions.
* **MKLA1**: uses the Mersenne Twister implementation available at MKL to generate one of the buffers of the dual-buffer for PRNs; if a Gaussian distribution is required this implementation uses the Box-Muller algorithm; this is the most computationally efficient implementation for servers with only multicore devices.
* **MKLA2**: similar to **MKLA1**, but each consumer thread has allocated a private subset of a single PRN buffer; may be computationally efficient in very specific scenarios.
* **MKLA3**: uses the same algorithms as **MKLA1** but implements a single PRN lockfree queue, where the producer pushes batches of PRNs when the amount of PRNs in the queue is lower than a given threshold, and the consumers simultaneously pop PRNs whenever necessary; may be computationally efficient in very specific scenarios.
* **MKLETH**: uses the same approach as **MKLA1** but offloads the PRNG to multicore or Knights Landing manycore servers over an interconnection supported by MPI; it uses, by default, an Ethernet interconnection.
* **STL**: uses the Mersenne Twister implementation available on the STL C++ library to generate a single PRN without resorting to any buffers; it is provided for compatibility.
* **PCG**: uses the _XSL_RR_RR_ PRNG available in the PCG family of PRNGs.
* **CURAND**: uses the Mersenne Twister algorithm available in the cuRAND CUDA library, coupled with the Box-Muller algorithm for Gaussian distributions. It uses a similar dual-buffer approach, where a buffer of PRNs is filled in the GPU device while the consumer threads use the buffer on the multicore memory. This is the most computationally efficient implementation for servers with accelerator devices.
* **KNC**: uses the same approach as in **CURAND**, resorting to the MKL implementation of the PRNG, but it is oriented to the Intel co-processor Xeon Phi Knights Corner.

# A Small Example