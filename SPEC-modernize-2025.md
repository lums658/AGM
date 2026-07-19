# AGM Modernization Spec — 2025+

**Epic**: Bring AGM up to date with modern C++/build practices
**Branch**: `lums-update-2026`
**Status**: AUDIT PHASE

---

## 1. Current State Summary

| Dimension | Current | Target |
|-----------|---------|--------|
| C++ Standard | C++11 | C++17 (minimum), C++20 where beneficial |
| CMake | 2.6.0 | 3.15+ |
| Boost | 1.55 (deeply entangled) | Minimal or zero Boost dependency |
| Smart Pointers | `boost::shared_ptr`, raw `new`/`delete`, `NULL` | `std::unique_ptr`, `std::shared_ptr`, `nullptr` |
| Threading | `boost::mutex`, `boost::barrier` | `std::mutex`, `std::barrier` (C++20) |
| Compilers tested | GCC 4.3+, ICC 10+ | GCC 12+, Clang 15+, modern ICC/oneAPI |

**Codebase size**: ~70K lines (45K headers, 25K source), 216 files touch Boost.

---

## 2. Boost Disentanglement (Primary Goal)

### How Boost Is Used — The Override Pattern

AGM does **not** vendor a full copy of Boost. Instead it uses a **namespace overlay**:

- **System Boost** is required (`find_package(Boost 1.52.0 REQUIRED COMPONENTS thread system random)`)
  and provides compiled libraries (`libboost_thread.a`, `libboost_system.a`, `libboost_random.a`)
  plus standard headers (`boost/config.hpp`, `boost/graph/graph_traits.hpp`, etc.)

- **AGM's `boost/` directory** is added to the include path with `BEFORE` priority
  (`include_directories(BEFORE ${PBGL_SOURCE_DIR})`) so it **shadows** system Boost headers
  for anything AGM overrides or extends.

What lives in the repo under `boost/` is **AGM's own code wearing Boost's namespace**:
- `boost/graph/agm/` — the AGM/EAGM framework (pure AGM)
- `boost/graph/distributed/` — PBGL v2 distributed algorithms (forked/extended BGL)
- `boost/property_map/parallel/` — distributed property maps (forked BGL)
- `boost/parallel/` — custom lock-free buffers

This means the disentanglement is really two problems:
1. **Rename/move AGM's own code** out of `boost/` into `agm/` namespace (we control this)
2. **Replace actual system Boost usage** with C++17/20 std:: equivalents

The dependency breaks into tiers:

### Tier 1 — Easy Replacements (std:: drop-ins)

| Boost Component | Files | Occurrences | Replacement |
|-----------------|-------|-------------|-------------|
| `boost::shared_ptr / weak_ptr` | 30 | 180+ | `std::shared_ptr / weak_ptr` |
| `boost::scoped_ptr / scoped_array` | 2 | ~5 | `std::unique_ptr / unique_ptr<T[]>` |
| `boost::tuple` | 8 | 20+ | `std::tuple` (already partially migrated) |
| `boost::function` | 15+ | 50+ | `std::function` |
| `boost::bind` | 10+ | 30+ | Lambdas or `std::bind` |
| `boost::unordered_set/map` | 5+ | 15+ | `std::unordered_set/map` |
| `boost::noncopyable` | 5+ | 10+ | `= delete` on copy ctor/assignment |
| `boost::static_assert` | 10+ | 20+ | `static_assert` |

**Estimated effort**: Small — mechanical find-and-replace with validation.

### Tier 2 — Moderate Replacements (need some refactoring)

| Boost Component | Files | Occurrences | Replacement Strategy |
|-----------------|-------|-------------|----------------------|
| `boost::mutex / recursive_mutex` | 27 | 225+ | `std::mutex`, `std::recursive_mutex` |
| `boost::barrier` | ~10 | 30+ | `std::barrier` (C++20) or custom shim |
| `boost::thread_specific_ptr<T>` | ~5 | 10+ | `thread_local` keyword |
| Boost.TypeTraits / `enable_if` | 23+ | 292+ | `<type_traits>`, `if constexpr` |
| Boost.MPL (`mpl::if_`, `mpl::and_`) | 20+ | 200+ | `std::conditional`, `std::conjunction`, C++20 concepts |
| Boost.Random | 39 | 225+ | `<random>` for standard distributions; keep custom splittable RNGs |
| Boost.Iterator (`iterator_facade`, etc.) | 10+ | 20+ | Custom iterators or C++20 ranges |
| `boost::optional` | ~5 | 10+ | `std::optional` |
| `boost::dynamic_bitset` | ~3 | 5+ | `std::vector<bool>` or custom |

**Estimated effort**: Medium — requires per-file refactoring, test validation.

### Tier 3 — Hard / Core Rewrites (AGM-specific abstractions)

These are the components with **no standard library equivalent**:

#### 3a. BGL Iteration Macros (367 uses in 65 files)
- `BGL_FORALL_VERTICES_T`, `BGL_FORALL_OUTEDGES_T`, `BGL_FORALL_EDGES_T`
- **Strategy**: Replace with explicit range-for or raw iterator loops
- **Risk**: Mechanical but tedious; each site needs correct iterator types

#### 3b. Boost.Graph Traits & Concepts (713 uses in 87 files)
- `graph_traits<G>::vertex_descriptor`, `edge_descriptor`, iterators
- `source()`, `target()`, `num_vertices()`, `out_edges()`, etc.
- **Strategy**: Define our own thin `agm::graph_traits` matching the same API
- **Risk**: Must maintain compatibility with CSR and adjacency list representations

#### 3c. Boost.PropertyMap (556 uses in 88 files)
- `distributed_property_map`, `iterator_property_map`, `local_property_map`
- `put()`, `get()` interface used everywhere
- **Strategy**: Build lightweight `agm::property_map` with same `put`/`get` interface
- **Risk**: Distributed property maps couple to MPI transport — hardest piece

#### 3d. Distributed Graph Data Structures
- `boost::graph::distributed::adjacency_list`
- `compressed_sparse_row_graph` (81 uses)
- **Strategy**: Own `agm::distributed_csr_graph` wrapping local CSR + distribution
- **Risk**: Core data structure; every algorithm depends on it

#### 3e. Other Hard Dependencies
- `boost::multi_index_container` (caching in distributed property maps)
- `boost::pool / object_pool` (memory allocation in AM++)
- `boost::intrusive::list / slist` (AM++ internals)

**Estimated effort**: Large — each sub-item is a focused project.

---

## 3. Build System Modernization

### CMake Upgrade (2.6 → 3.15+)
- [ ] Bump `cmake_minimum_required(VERSION 3.15)`
- [ ] Use target-based commands (`target_compile_features`, `target_link_libraries`)
- [ ] Replace manual `-std=c++11` with `target_compile_features(... cxx_std_17)`
- [ ] Use `FetchContent` or `find_package` for dependencies
- [ ] Modernize `FindAM++.cmake`, `FindlibCDS.cmake`, `FindlibNBC.cmake`
- [ ] Add proper install targets and export sets

### Build Script Cleanup
- [ ] `build.sh` — remove hardcoded `-std=c++11`, update paths
- [ ] Remove references to Blue Gene/P, Edison, Cori (retired HPC systems)
- [ ] `pat.sh`, `qsubi.sh` — evaluate if still needed

---

## 4. C++ Modernization (Beyond Boost)

### Language Features to Adopt
- [ ] `nullptr` everywhere (replace `NULL`, bare `0`)
- [ ] `auto` for iterator types and complex template expressions
- [ ] Structured bindings for tuple unpacking (`auto [v, level] = work_item;`)
- [ ] `constexpr` where applicable
- [ ] `if constexpr` to replace SFINAE / `enable_if` patterns
- [ ] `std::string_view` for non-owning string parameters
- [ ] `[[nodiscard]]` on functions that return values callers must check

### Concurrency
- [ ] Audit all `std::atomic` usage (only 6 current uses — likely under-atomicized)
- [ ] Fix thread-safety issues in `gc.hpp` (graph coloring marked "not thread safe")
- [ ] Resolve barrier/synchronization TODOs in `eagm_dynamic_buckets.hpp`
- [ ] Review CAS patterns for correctness on modern hardware

---

## 5. Tech Debt & Known Issues

### TODOs/FIXMEs in Code (24 found)
Key items:
- `gc.hpp:46` — "HACK! Need to fix it properly"
- `gc.hpp:135` — "this is not thread safe!"
- `eagm_dynamic_buckets.hpp:212` — "Must pass MPI data type from top!!"
- `eagm_node_defs.hpp:1007` — "revisit clear functions"
- `bucket_handler.hpp:131` — needs refactoring
- Multiple unspecified `TODO` markers in eagm_dynamic_buckets.hpp

### Recent Deadlock History
- Commits 4d5cfe9, 3fe7b0b, d0ced30 all address deadlocks
- Global chaotic ordering hangs under certain conditions
- Flushing-based concurrency fix applied but may need deeper review

### Documentation
- README references Boost 1.55, CMake 2.6 — needs update
- OLD_README references retired infrastructure (lamboot, Active Pebbles)
- Inline code comments sparse in template-heavy sections

---

## 6. AM++ Separation

AM++ (`runtime/am++/`) is an **unmodified copy** of the AM++ active messaging library
(Indiana University, Jeremiah Willcock / Andrew Lumsdaine). Only 2 files were added by
the AGM authors (`dummy_buffer_sorter.hpp`, `size_coalesced_message_type.hpp`) — and both
are additions to AM++ itself, not AGM-specific patches.

A modernized AM++ install already exists at `~/usr/local/ampp/` with:
- All `boost::*` → `std::*` replacements done (shared_ptr, mutex, barrier, function, bind, etc.)
- `std::barrier` (C++20), `std::atomic`, custom `thread_local_ptr<T>`
- Proper CMake config (`find_package(ampp)`)
- Same file set (minus `detail/nbc_check.hpp` which was for optional libNBC)
- Dynamic library (`libampp.dylib`) instead of static

**Action**: Delete `runtime/am++/` and link against the external modernized AM++ install.
This immediately eliminates ~40 files of Boost-entangled code from the tree.

---

## 7. Proposed Phasing

### Phase 0 — Baseline Testing (BEFORE any code changes)
Establish a repeatable correctness + performance baseline so we can detect regressions.

**Existing infrastructure**:
- Every AGM algorithm has a `verify()` method (BFS, SSSP, CC, MIS, k-Core, GC, PageRank)
- All drivers accept `--verify` flag
- `europar_tests` and `performance_test` are the main test executables
- CTest integration exists in CMake

**What's needed**:
1. Build AGM as-is on current machine (need Boost + MPI + libCDS installed)
2. Create `test/baseline.sh` — local-machine test script:
   - `mpirun -np 1` and `mpirun -np 2` (or `-np 4` if cores allow)
   - Small scale (`--scale 12-15`) so tests complete in seconds
   - Cover all 7 algorithm families with `--verify`
   - Multiple thread counts (`--threads 1,2,4`)
3. Create `test/benchmark.sh` — performance capture:
   - Same configurations but with timing output parsed to JSON/CSV
   - Run 3-5 iterations per config for statistical stability
4. Save baseline results in `test/baseline-results/` for comparison

**Re-run protocol**: After each modernization step, run both scripts and compare.

### Phase 0.5 — AM++ Separation
- Delete `runtime/am++/`
- Point CMake at external `~/usr/local/ampp/` install via `find_package(ampp)`
- Re-run baseline to confirm no regression

### Phase 1 — Quick Wins
- Tier 1 Boost replacements (shared_ptr, tuple, function, bind, etc.)
- `NULL` → `nullptr`
- CMake minimum version bump
- C++17 flag in build

### Phase 2 — Threading & Utilities
- Tier 2 Boost replacements (mutex, barrier, type_traits, MPL, random)
- Thread-safety fixes (gc.hpp, eagm_dynamic_buckets.hpp)
- Build script cleanup

### Phase 3 — Core Disentanglement
- Define `agm::graph_traits` abstraction layer
- Replace BGL macros with explicit loops
- Build `agm::property_map` (local first, then distributed)
- Migrate graph data structures away from BGL

### Phase 4 — Polish
- Address remaining TODOs/FIXMEs
- Update documentation and README
- CI/CD setup
- Compilation time optimization

---

## 7. Files Most Entangled with Boost (Top 10)

1. `boost/property_map/parallel/distributed_property_map.hpp` — 60+ property_map uses
2. `boost/graph/distributed/compressed_sparse_row_graph.hpp` — 84+ uses
3. `boost/graph/distributed/vertex_list_adaptor.hpp` — 36+ uses
4. `boost/graph/agm/algorithms/sssp.hpp` — 38+ uses
5. `boost/graph/agm/algorithms/mis.hpp` — 50+ uses
6. `boost/graph/agm/algorithms/bfs.hpp` — 30+ uses
7. `runtime/am++/transport.hpp` — 33+ uses
8. `runtime/am++/make_mpi_datatype.hpp` — MPI type generation
9. `boost/graph/distributed/adjacency_list.hpp` — 186 property_map uses
10. `boost/parallel/append_buffer.hpp` — custom lock-free buffer
