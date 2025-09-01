# Virtual_Memory_Simulation

It’s a comprehensive project on simulating virtual memory with demand paging, inter-process communication, and page replacement.

## Features

- **Demand Paging**: Simulates loading pages into memory only when they are accessed.
- **Inter-Process Communication (IPC)**: Uses message queues and shared memory for communication between processes.
- **Page Replacement**: Implements the Least Recently Used (LRU) page replacement algorithm.
- **Process Scheduling**: Manages multiple processes and their memory requests using a scheduler.
- **Statistics**: Tracks page faults and invalid page references for each process.

## How It Works

1. **Initialization**:
   - Shared memory and message queues are initialized to facilitate communication and memory management.
   - Processes are spawned to simulate the scheduler, MMU, and user processes.

2. **Scheduler**:
   - Coordinates process execution by signaling processes and waiting for their responses.

3. **Memory Management Unit (MMU)**:
   - Handles memory requests, checks page validity, and manages page faults using the LRU algorithm.

4. **Processes**:
   - Generate memory access requests and communicate with the MMU for page access.

5. **Output**:
   - Logs global ordering of memory accesses, page fault sequences, invalid page references, and statistics.

## Project Structure

- **`Master.c`**: Main driver program that initializes shared memory, message queues, and spawns child processes.
- **`sched.c`**: Implements the scheduler to manage process execution.
- **`MMU.c`**: Simulates the Memory Management Unit for handling memory requests.
- **`process.c`**: Represents individual processes generating memory access requests.
- **`result.txt`**: Stores the output of the simulation, including logs and statistics.

## Compilation and Execution

### Prerequisites

- A Linux-based system with support for System V IPC.
- GCC compiler.

### Compilation

Compile the source files using the following commands:

```bash
gcc -o master [Master.c](http://_vscodecontentref_/1) -lrt
gcc -o sched [sched.c](http://_vscodecontentref_/2) -lrt
gcc -o mmu [MMU.c](http://_vscodecontentref_/3) -lrt
gcc -o process [process.c](http://_vscodecontentref_/4) -lrt
```

### Execution

Run the simulation by executing the master program:

```bash
./master
```

Follow the prompts to configure the simulation parameters

## Output Example

The simulation generates the following output in result.txt:

```bash
Global ordering - (0,1,1)
Page fault sequence - (1,3)
Invalid page reference - (2,4)
Process 1: No. of Page faults = 5, No. of Invalid page references = 1
```

### Future Enhancements

Add support for additional page replacement algorithms (e.g., FIFO, Optimal).
Improve logging and visualization of memory access patterns.
Extend the simulation to include dynamic memory allocation.

### License

This project is for educational purposes and does not include a specific license. Feel free to use and modify it as needed.

