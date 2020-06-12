## Python multi-threading

Python employs multi-threading. Additionally some external libraries e.g.
numerical algebra have threading support for matrix and vector operations. I
have still not completely understood how this affects the performance.

| Python distro | Version | Architecture | Libraries |
|---------------| ------- |--------------|-----------|
| Arch Linux OS | latest | `x86_64` | cblas, lapack |
| Anaconda | 2020.02 | `x86_64` | MKL |
| Anaconda | 2020.02 | `ppc64le` | OpenBLAS |

## Multi-socket runs

On computers with multiple sockets the default behaviour is to distribute the
threads evenly across sockets. This appears to have a detrimental effect to the
speed of the program. To force a single socket run in LSF add `distripute=pack`
to your resource string e.g.:

```
#BSUB -n 1
#BSUB -R "span[ptile=1] affinity[core(4):distribute=pack]"
```

This creates 1 task (python) which can take advantage of 4 cores (e.g. 4
threads) that will be packed onto as few sockets as possible.
