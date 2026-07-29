### kvstore ###
A networked key-value store written in C++.

## Features ##
- TCP server with thread pool dispatch for concurrent connections
- ThreadSafeCache - core in-memory key-value store
- Protocol namespace for command parsing/formatting
- Write-Ahead Log (WAL) for durability
- BenchmarkClient for load testing

## Usage ##
To compile type:
``` make kvstore ```

To run or run valgrind:
``` make run ```
``` make val ```
