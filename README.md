# ROCm MLIR Compiler

Custom MLIR compiler passes for AMD ROCm.

## Passes
- Kernel fusion
- Memory layout optimization
- Loop tiling & vectorization
- Tensor contraction mapping

## Building
```bash
cmake -B build -DLLVM_DIR=/opt/rocm/llvm/lib/cmake/llvm
make -C build -j$(nproc)
```
