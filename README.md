# redis-lite

A Redis-compatible server written from scratch in C++20.
Single-threaded event loop, RESP2 protocol, no external libraries.

## Build & run
    cmake -B build -S .
    cmake --build build
    ./build/redis-lite

## Test
    redis-cli -p 6379 ping