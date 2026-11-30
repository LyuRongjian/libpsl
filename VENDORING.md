# Webglance vendor snapshot: libpsl 0.23.3

This repository is a source mirror used by
[webglance](https://github.com/LyuRongjian/webglance). It is not the upstream
development repository.

- Upstream: <https://github.com/rockdaboot/libpsl>, tag `0.23.3`
- Webglance compiles `src/psl.c` and
  `src/lookup_string_in_fixed_set.c` with `ENABLE_BUILTIN`.
- Included generated data: `src/suffixes_dafsa.h` (356,001 bytes), generated
  from `list/public_suffix_list.dat` by `src/psl-make-dafsa` using the
  `cxx+` output format. It is kept in the tree so the build remains offline.
- `list/public_suffix_list.dat` is included for provenance.
- The upstream `.gitmodules` pointer for `list` was removed because the data
  file is stored directly in this snapshot.
- License: MIT; see `LICENSE` (and `COPYING`).

The pin is recorded in the parent repository's `deps/VERSIONS.md` and
`.gitmodules`.
