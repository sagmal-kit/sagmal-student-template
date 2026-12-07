# SAGMAL project repository

This is your private repository for the programming project of the course
SAGMAL (KIT, winter term 2026/27). You write your code in `src/`:

- `src/spmv.hpp`: kernel K1 (SpMV);
- `src/spgemm.hpp`: kernel K2 (SpGEMM with a mask);
- `src/kernels.cpp`: the registration of the two kernels.

The parts of the graph algorithms come in a later framework version, for
all students at the same time.

CMake gets the SAGMAL framework from GitHub at a fixed version. The tag
`GIT_TAG` in `CMakeLists.txt` sets this version. CI builds your code with
the sanitizers and checks K1 and K2 on the small cases after each push to
`main` (`.github/workflows/ci.yml`).

## First commands

Run these commands in the root folder of this repository. In the course
profile of bwJupyter, keep the repository in `/home/jovyan/work`. Only this
folder stays after a restart.

```bash
cmake --preset host-release
cmake --build --preset host-release -j 4
build/host-release/runner --part spmv --mode seq --repetitions 1
```

The third command checks your K1 on the small cases. Before you write K1,
most checks fail. Give `-j 4` to each build: without it, the build can start
too many compiler jobs for the memory of a bwJupyter container.

The links below point to the framework version of `GIT_TAG`.

## More information

- [QUICKSTART.md](https://github.com/sagmal-kit/sagmal-framework/blob/v0.2.0/QUICKSTART.md):
  the first session on bwJupyter, step by step.
- [README.md](https://github.com/sagmal-kit/sagmal-framework/blob/v0.2.0/README.md):
  the student guide of the framework.
