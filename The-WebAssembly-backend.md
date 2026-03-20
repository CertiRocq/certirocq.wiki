# Obtaining a Wasm binary
Use the `CertiRocq` command as described [here](https://github.com/CertiRocq/certirocq/wiki/The-CertiRocq-plugin#compiling-gallina-to-wasm).

# Running the Wasm binary
To run a CertiRocq-generated Wasm binary one needs a small helper script that
1) sets up the Wasm runtime
2) invokes the main function
3) obtains and pretty-prints the result.

CertiRocq-generated Wasm binaries should run with any modern Wasm runtime (supporting Wasm 1.0 and Tail calls).
We provide the setup for the two most common Wasm runtimes: [Wasmtime+Python](https://github.com/womeier/certicoqwasm-testing/blob/master/evaluation/run-wasmtime.py) and [Node+JavaScript](https://github.com/CertiRocq/certirocq/blob/master/benchmarks/wasm/js/run_wasm.js), 

It is also possible to insert custom Wasm code into the binary that interacts with the generated parts directly. This may be a bit tricky though, see e.g. the snippet [here](https://github.com/womeier/certicoqwasm-testing/blob/master/demo_blockchain_smartcontract/certicoqwasm/src/insert.wat) and the corresponding [Makefile](https://github.com/womeier/certicoqwasm-testing/blob/master/demo_blockchain_smartcontract/Makefile#L6).

# Memory
Constructor values are stored in the Wasm binary's linear memory using a very similar layout as the [C backend](https://github.com/CertiRocq/certirocq/wiki/Memory-Model-and-Garbage-Collection#value-representation). Instead of the 64-bit pointers in C, Wasm's linear memory is indexed by `i32` values.

As opposed to the C backend, there is no garbage collection: Memory is not freed and old values are not overwritten.
Wasm's linear memory is limited to 2GB (a future proposal may change that), this means that running the Wasm binary of a very large Gallina program may run out of memory, which is indicated by the `public` `out_of_mem` being set to 1.

Wasm 3.0 introduces garbage-collected structs and arrays, but these are not yet formalized in WasmCert and thus not used.

# Examples
In addition to the benchmarks in `benchmarks/wasm`, there is an example setup in [this repo](https://github.com/womeier/certicoqwasm-testing/tree/master/examples/certicoqwasm) that we recommend to follow.