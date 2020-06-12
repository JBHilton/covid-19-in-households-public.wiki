Trying to understand computational bottlenecks of the current implementation.

We are experimenting with two profilers:

 * [cProfile](https://docs.python.org/3/library/profile.html) a deterministic
   profiler internal to Python. Large overhead but very accurate as all calls
   are being traced.
 * [gperftools](https://github.com/gperftools/gperftools) - a
   non-deterministic, general-purpose profiler with low-overhead. It is based
   on interrupting the program at random and inspecting the stack trace.

To analyse the output e.g. view statistics or generate [call
graphs](https://en.wikipedia.org/wiki/Call_graph) we use:

 * Python `pstats` module.
 * [gprof2dot](https://github.com/jrfonseca/gprof2dot) tool for converting
   profile data to graphs.
 * [GraphVis](https://graphviz.org/) for graph visualisation.

## How to run cProfile?

```bash
python -m cProfile -o /tmp/short_run.prof examples/uk/short_run.py
gprof2dot -f pstats /tmp/short_run.prof -o /tmp/call.dot
# GV tool for layered drawing of directed graphs
dot -Tps2 /tmp/call.dot -o call4.ps | ps2pdf call4.ps
```


## How to run gperftools?

To create a profile with `gperftools` we need to either link or preload the
profiler library. As we're working with Python, preload is preferred.
`CPUPROFILE` allows us to specify the output file.

```bash
LD_PRELOAD=${GPERFTOOLS_PREFIX}/lib/libprofiler.so \
CPUPROFILE=/tmp/short_run.prof \
python examples/uk/short_run.py
# To generate tabular data with statistics
pprof --text --lines /usr/bin/python /tmp/short_run.prof > short_run.txt
# To generate a PDF call graph
pprof --pdf /usr/bin/python /tmp/short_run.prof > short_run.pdf
```
Note: the reason to use a general-purpose tool such as gperftools is to see the
effect of external libraries that Python is using. These will not be visible
from the interpreter perspective.


## Current result

To generate the call graph we fix the simulation time to 1.0 and start with the
state when the internal matrix is already computed. The result with cProfile
below:

![Call graph](images/call_graph.png)
