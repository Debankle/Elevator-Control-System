# Elevator Control System
 
A simulated multi-car elevator system written in C, split into five components (car, central controller, floor call pads, in-car controls, and a safety monitor) that talk to each other over TCP/IP and POSIX shared memory.
 
## How it works
 
Each elevator car runs as its own process with a shared memory segment tracking its state (floor, door status, buttons, faults). The controller is a TCP server that gets registered by each car, receives floor requests from call pads, and works out which car to dispatch and where to send it next — using a destination-dispatch scheduling algorithm that tries to minimise the number of direction changes each car makes while working through its queue.
 
Synchronisation between processes is handled with pthread mutexes and condition variables over shared memory rather than polling — components block until something actually changes rather than burning CPU checking in a loop.
 
## Safety system
 
A separate safety-monitoring component watches for door obstructions, emergency stops, and inconsistent state, written to MISRA-C guidelines with documented justification for any deviations from the standard.
 
## Stack
 
C, POSIX threads & shared memory, TCP/IP sockets, Make

