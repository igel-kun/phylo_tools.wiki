# Installation

## Requirements

The toolkit currently requires:

- `g++-14`
- `cmake`
- `make`

No external libraries or dependencies are required.

The codebase uses modern C++20 features extensively.

---

## Build Instructions

Clone the repository:

```bash
git clone <repository-url>
cd <repository>
```

Create a build directory:

```bash
mkdir build
cd build
```

Configure the project:

```bash
cmake ..
```

Compile:

```bash
make -j
```

The main executable will be generated as:

```bash
./diversity
```

---

## Optional Build Flags

The project exposes several optional CMake configuration flags.

Examples:

```bash
cmake -DDEBUG=ON ..
cmake -DASAN=ON ..
cmake -DSTATIC=ON ..
```

### Available Build Options

| Option | Meaning |
|---|---|
| `DEBUG` | Enable debug mode |
| `ASAN` | Enable AddressSanitizer |
| `STATIC` | Produce statically linked binaries |
| `GRAPHITE` | Enable Graphite loop optimizations |
| `STATISTICS` | Collect algorithmic statistics |
| `DFSCORO` | Enable coroutine-based DFS implementation |
| `FATAL` | Stop compilation after first fatal warning |

---

### Debug Builds

A debug build enables:

- additional runtime assertions,
- extensive diagnostics,
- optional brute-force verification support,
- AddressSanitizer integration.

Example:

```bash
cmake -DDEBUG=ON -DASAN=ON ..
```

---

### Static Builds

To produce statically linked binaries:

```bash
cmake -DSTATIC=ON ..
```

This may improve portability when deploying binaries across systems.

---

### Performance-Oriented Builds

Release builds automatically enable aggressive optimization flags including:

- `-Ofast`
- `-march=native`

Optional Graphite optimizations may additionally be enabled via:

```bash
cmake -DGRAPHITE=ON ..
```

These optimizations may improve performance for some large optimization workloads.

