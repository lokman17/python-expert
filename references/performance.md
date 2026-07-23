# Python Performance & Concurrency Reference

## Table of Contents
1. Concurrency Models (Asyncio vs Multiprocessing)
2. Memory Management & Generators
3. Profiling & Bottleneck Identification

## 1. Concurrency Models
- **I/O-Bound**: Use `asyncio` with `async/await` syntax for high-throughput network or file operations.
- **CPU-Bound**: Bypass the Global Interpreter Lock (GIL) using the `multiprocessing` module or `concurrent.futures.ProcessPoolExecutor`.

## 2. Memory Optimization
- Use generator expressions (`(x for x in data)`) instead of list comprehensions for large datasets to stream items lazily.
- Utilize `__slots__` in classes with large numbers of instances to significantly reduce memory footprint.

## 3. Profiling
- Use built-in tools like `cProfile` or the `timeit` module to measure execution time.
- Use `tracemalloc` to track memory allocation blocks and locate leaks.