# Physics: ubODE and Rapier

This page tells the story of four days of physics work in DreamGrid (2026-11-05 to 2026-11-08): what we measured, what we changed in ubODE, how we added Rapier as an experimental engine, every test we wrote, and where things stand.

## Summary

- **The problem.** A large mesh region (DragonFyre) took about 19 s to start, and 15 s of that was ubODE physics.
- **ubODE fix ([PR 48](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/48)).** One slow loop in ubODE's mesh preparation was rewritten. The physics start-up went from 15.4 s to 1.5 s and the region came up in 5.6 s instead of 19.7 s. Collisions are unchanged: 0 triangles differ.
- **Rapier ([PR 50](https://github.com/ystudy/DreamGrid-Opensim_Linux/pull/50)).** Rapier is a modern physics engine written in Rust. We added it as a third engine behind OpenSim's BulletSim module ("BulletS"), so it reuses all of BulletS's linksets, vehicles, avatars and terrain code. It is offered as **"Rapier (experimental)"** on Linux x64 and Windows x64. ubODE stays the default.
- **Speed.** Rapier is much faster in busy scenes: a 500-prim pile costs 7.6 ms per frame against ubODE's 48.4 ms. It never overloads where ubODE does. In small scenes, especially with avatars, it is still a little slower, though both engines are far under 1 ms there.
- **Feel.** At the owner's request, Rapier's avatars and objects were tuned to feel like ubODE's. Bullet's own behaviour was left as it was, apart from two shared bug fixes.
- **Memory.** Rapier first used about 540 MB more than ubODE on DragonFyre. After four fixes, including a small patch to Rapier's collision library, it settles at 643 MB against ubODE's 636 MB.
- **Tests.** 299 C# test cases in `tests/DreamGrid.Physics.Rapier.Tests`, 12 Rust tests for the patch, launcher and smoke tests, and benches on a small Debian 12 test VM (2 vCPU, 1.9 GB).

A few words used on this page:

| Term | Meaning |
|---|---|
| **Frame** | One OpenSim simulator update, about 91 ms. Physics, scripts and networking all share it. |
| **p50 / p99** | The median (half the frames were faster) and the 99th percentile (only 1 frame in 100 was slower). |
| **Time dilation** | How fast the region runs compared with real time. 1.0 is normal; 0.25 means the region runs at a quarter speed because a frame takes too long. |
| **Trimesh** | A collision shape made of triangles, used for mesh objects. Exact, but costly in memory. |
| **Convex hull** | The smallest "shrink-wrapped" solid with no dents around a set of points. Cheap and fast to collide. |
| **Substep** | A physics step inside a frame. ubODE uses 0.02 s steps, about 4.5 per frame. |

## 1. Why we looked at physics

On 2026-11-05 we built a region start-up benchmark on the Debian 12 test VM: an isolated copy of OpenSim with its own database, so the real grid was never touched. Synthetic regions started fast (a 15,000-prim region with 1,500 scripts came up in 3.9 s warm). Real content did not.

| Region | Objects | Prims | Scripts | Meshes | Start-up (warm) | Of which physics |
|---|---|---|---|---|---|---|
| Mountain Retreat | 282 | 3,060 | 172 | none | 3.9 s | 1.7 s |
| DragonFyre | 4,090 | 13,534 | 905 | about 5,000 | 19 s | 15 s |

So physics, not booting, the database or scripts, was what made mesh regions slow to start.

The same day we tried a **freeze/wake prototype**. A region's program is put into a Linux cgroup and frozen, and its memory is pushed out to swap. A small watcher wakes it when someone "knocks" (a login or a teleport arrives on its ports). Freezing DragonFyre took 0.005 s and its RAM went from 468 MB to 82 MB. After 5 minutes frozen, the web status answered 0.14 s after the wake, the database write worked and there were no log errors. In a real teleport test, the region was awake 0.013 s after the knock. Waking is far faster than a 19 s cold start. That made start-up time and memory while frozen the two numbers to watch.

## 2. The ubODE fix (PR 48)

### What was slow

We added temporary timers to ubODE. Of DragonFyre's 15.1 s of physics start-up, **14.1 s was one native ODE function**, `dGeomTriMeshDataPreprocess`, run on one thread for 4,498 trimeshes with 2.85 million triangles. Decoding the meshes took only 0.6 s, so more mesh threads would not have helped.

The cause is in `dxTriMeshData::Preprocess` (`collision_trimesh_opcode.cpp` in opensim-libs' ubODE). For every concave edge, its last pass scans every edge of the mesh again. That is O(concave edges × edges) per mesh. Upstream ODE removed the same pattern in November 2016; ubODE is based on ODE 0.13.1 (2014) and still had it.

### The fix

Mark both vertices of every concave edge in a per-vertex array, then make one pass over the edges and clear the flags of marked vertices. The old loop cleared a vertex's flags when that vertex belonged to any concave edge, which is exactly what the array records, so the result is the same. It is about 15 lines and costs one byte per vertex during the call.

| ubODE library | Physics start-up | Region up |
|---|---|---|
| Shipped binary from opensim-libs | 15.4 s | 19.7 s |
| Same source, built by us, unchanged | 13.7 s | 18.1 s |
| Same source with the fix | **1.5 s** (two runs) | **5.6 s** (two runs) |

A check build ran the old and the new code side by side on every DragonFyre mesh: **0 differing meshes and 0 differing triangles** out of more than 4,000 meshes and 2.4 million triangles. The patched library exports the same 619 functions as the shipped one. On the VM's grid, the Test region's physics start-up went from 15.6 s to 0.6 s.

### What PR 48 contains

Branch `feature/ubode-preprocess-fix`, folder `ThirdParty/ubODE`:

- the fix as a `git format-patch` against opensim-libs, ready to send upstream;
- the side-by-side check patch (not for release);
- `build-linux.sh` and `build-windows.ps1`, which fetch the pinned opensim-libs commit (`source.env`), apply a patch and build;
- a `ubode` GitHub workflow that builds Linux x64 and arm64 (in Debian 12) and Windows x64, and checks exports and imports. The Windows build uses `/d2FH4-`, so it does not import `VCRUNTIME140_1`;
- the rebuilt `bin/lib64` libraries (workflow run 42248258902, commit `18d0ca3`, shipped in commit `77725083`);
- `UPSTREAM-ODE-REVIEW.md`. The macOS library is unchanged.

### Why not switch to upstream ODE

Upstream ODE is at 0.16.6. ubODE rewrote ODE's solver (`quickstep.cpp`, `step.cpp`, about 7,700 changed lines), most trimesh colliders, rays and spaces. It also adds its own terrain geom, whose 4 functions OpenSim calls and upstream lacks. OpenSim's C# calls 104 ODE functions. Moving to 0.16 would mean porting all of that and re-testing vehicles, avatars and terrain, for little gain. The review lists a few small upstream changes worth taking one at a time. It also flags a likely ubODE bug: mesh triangles smaller than about 1.7 cm² seem to be ignored by every mesh collider. That has not been tested in-world yet.

PR 48 has **not yet been sent upstream** to opensim-libs.

## 3. Rapier feasibility

### Standalone benchmark

The owner asked whether Rapier could replace ubODE, and said **not to test BulletSim**. We first measured ubODE (the PR 48 build) inside OpenSim with a bench-only frame logger. Then we rebuilt the same test scenes in a standalone Rust program, using ubODE's settings (0.02 s steps, the same shapes, friction and damping).

- **pile-N**: N prims (boxes, spheres, cylinders, 0.5 m) dropped into one big touching pile.
- **kick-N**: N prims spread over the region, each pushed and spun by its script every 2–4 s.

Physics ms per frame, p50, one thread:

| Scene | ubODE (in OpenSim) | Rapier 0.22 | Rapier 0.36.1 | 0.36.1, sleeping off |
|---|---|---|---|---|
| pile-100 | 3.9 | 0.10 | 0.05 | 0.64 |
| pile-500 | 48 | 1.1 | 0.95 | 5.0 |
| pile-1000 | 113 † | 30 | 2.0 | 10.8 |
| pile-2000 | 120 † | 63 | 23 | 25 |
| kick-100 | 1.5 | 1.8 | 1.1 | 1.1 |
| kick-500 | 10.4 | 10.1 | 6.1 | 6.2 |
| kick-1000 | 29 | 21 | 12.1 | 12.3 |
| kick-2000 | 121 † | 44 | 26 | 26 |

† ubODE overloaded: time dilation 0.20–0.26, so the real demand was about 4× higher.

Rapier 0.36.1 was 1.6–5× faster than 0.22, so we targeted 0.36.1. ubODE's piles never go to sleep (its rest thresholds are strict), so "sleeping off" is the like-for-like column. Timers inside ubODE showed that OpenSim's own C# work is only 1–5% of ubODE's time, so the comparison is fair. Caveats: standalone, no OpenSim glue, and solver quality not compared.

### Why a BulletS backend, not a new physics module

OpenSim's BulletS module (about 22,600 lines of C#) talks to its engine only through one interface, `BSAPITemplate`, with two existing backends: `BSAPIUnman` (native BulletSim) and `BSAPIXNA` (managed). A desk check mapped all 184 members onto Rapier's official C API (`rapier.h`): of the 102 methods BulletS really calls, 36 map directly, 64 are emulated in C# (15 of those are no-ops), and 2 are sleep-tuning gaps that can be ignored. Nothing needed a change inside Rapier.

A third backend, `BSAPIRapier`, therefore reuses all of BulletS's linksets, vehicles, avatar movement, terrain and materials. A new module from scratch would have meant rewriting all of that. The catch is that the interface mirrors Bullet's ideas (motion states, activation states, compound shapes, 6-DOF springs), so some calls need translating.

## 4. The integration plan, Tasks 1–13 (2026-11-06)

The plan (`docs/superpowers/plans/2026-11-06-rapier-opensim-integration.md`) had 13 tasks. Each was implemented, reviewed and fixed before the next started.

| Task | What it built |
|---|---|
| 1 | The native library: Rapier v0.36.1 pinned by commit, `Cargo.lock` and Rust 1.99.1 pinned, built with `--locked`. Shipped in `bin/lib64`. The P/Invoke layer `RapierNative.cs` is the only C# file that knows `rapier.h`'s layout. It checks the ABI and struct sizes at start-up. Plus the `rapier.yml` workflow. |
| 2 | The `BSAPIRapier` skeleton and engine selection (`[BulletSim] BulletEngine=Rapier`). If the engine can't load, the region fails with a clear message instead of a crash. There is no silent fallback to another engine. |
| 3 | Heightfield terrain, ground plane and ray casts, with placement pinned to 1 cm. |
| 4 | BulletSim-compatible update reporting (the same position, velocity and rotation tolerances as BulletSim). |
| 5 | Collision flags, collision reporting and volume detect. |
| 6 | Sleep (activation), collision groups, materials, damping, axis factors and CCD (fast-object collision checks). |
| 7 | Mesh, hull and scaled shapes. |
| 8 | Compound shapes and linksets: one collider per child on the root body. |
| 9 | Constraints, axis locks and springs, through Rapier's generic 6-axis joint. |
| 10 | Avatars on BulletS's own character code. |
| 11 | Every remaining interface member (no `NotImplementedException` left). |
| 12 | Launcher option "Rapier (experimental)", smoke check and CI steps. |
| 13 | The bench on the VM and the in-world gates. |

After Task 13 a whole-branch review asked for a lifecycle leak test, a test that a failed native call doesn't stop the step, a log line naming the library file, and more struct-size checks. It also asked to stop offering Rapier on arm64 until its library ships. A follow-up fixed a crash when a region restarts in the same program: BulletS's process-wide shape caches held shapes that the old world had freed.

### Task 13: the first in-OpenSim numbers

Physics ms per frame, p50, 30–90 s after load:

| Scene | ubODE | Rapier (Task 13) |
|---|---|---|
| pile-500 | 48.4 | 10.87 |
| kick-100 | 1.46 | 2.99 |
| kick-1000 | 29.33 | 26.48 |
| cars-50 | 1.20 | 3.31 |
| npcs-50 | 0.38 | 2.12 |
| DragonFyre + pile-500 | 54.84 | 14.16 |

Rapier was faster in the busy scenes, but much of the standalone gain was lost inside OpenSim (pile-500: 0.95 → 10.9 ms). It was slower than ubODE in 9 of 16 scenes, though all of those were under 13 ms. kick-1000 missed its 15 ms target. On DragonFyre start-up, physics took about 4.0 s against ubODE's 1.6 s, within the "no more than 3 s slower" gate. Memory was 1.1–1.4 GB against about 0.5 GB.

Kicked objects and cars that reach the region edge were stopped with "went out of bounds" errors under Rapier only. The review found this is BulletS's normal edge behaviour (ubODE stops such objects itself, before OpenSim's border code sees them), made more frequent by Rapier's lower friction. It is not a backend bug.

## 5. Speed Steps 1–3 (2026-11-07)

A profiling run showed where the time went. Piles didn't sleep, because BulletS multiplies frictions (0.6 × 0.3 = 0.18 on the sloped bench terrain). Collision gathering cost 3.9–4.3 ms per frame. BulletS stepped at 1/60 s, 5.46 substeps per frame against ubODE's 4.55. OpenSim's own C# work was small, 0.1–1.4 ms, about what ubODE has. The run also found that BulletS's terrain height lookup is wrong on slopes for every Bullet engine.

### Step 1: collisions, step length, cylinders, rays

| Commit | Change |
|---|---|
| `9e879f3d` | Collisions are gathered once per frame from Rapier's event list and one world-level pair query, not per collider per substep. The reporting rules are unchanged. |
| `964ab982` | Rapier steps 0.02 s by default, like ubODE. A `FixedTimeStep` set in the INI still wins; Bullet keeps 1/60. |
| `8c0723b3`, `10f143d5` | Plain prim cylinders get Rapier's native cylinder instead of a convex hull. |
| `954a28c8` | Rays update collider poses only when C# changed one. |
| `167520cf` | No logging work in collision dispatch when logging is off. |

### Step 2: profile only

The parallel Rapier build, even at one thread, wakes a worker thread every step. After the ~90 ms gap between frames that costs 35–40 µs per step: 0.17 ms per frame in an idle world, 0.30 ms with 50 avatars. Avatars were boxes (BulletS's default), and setting their rotation every frame teleported them.

### Step 3: the small-scene fixes

| Commit | Change |
|---|---|
| `24f78b16` | Two builds per platform: `rapier` (no parallel feature) for 1 thread, the default, and `rapier_mt` (parallel), loaded when `RapierNumThreads` is more than 1. |
| `395720aa` | Capsule avatars by default under Rapier, as tall and heavy as the box. |
| `268ed89b` | The avatar's rotation is set only when its yaw really changed (tolerance 0.001 rad). |
| `126a8e8c` | Faster binding of the native imports (260 ms → 4 ms at start-up). |

### Bench results after each step

Physics ms per frame, p50, one Rapier thread:

| Scene | ubODE | Task 13 | Step 1 | Step 3 | Step 3 vs ubODE |
|---|---|---|---|---|---|
| pile-100 | 3.94 | 1.14 | 0.57 | 0.48 | 0.12× |
| pile-500 | 48.4 | 10.87 | 8.12 | 7.58 | 0.16× |
| pile-1000 | 112.9 † | 20.43 | 15.58 | 15.19 | 0.13× |
| pile-2000 | 119.6 † | 39.68 | 37.74 | 35.88 | 0.30× |
| kick-100 | 1.46 | 2.99 | 2.54 | 2.12 | 1.45× |
| kick-500 | 10.37 | 12.46 | 9.61 | 8.92 | 0.86× |
| kick-1000 | 29.33 | 26.48 | 20.60 | 19.62 | 0.67× |
| kick-2000 | 121.4 † | 57.87 | 46.85 | 45.91 | 0.38× |
| cars-20 | 1.27 | 2.45 | 2.24 | 1.34 | 1.06× |
| cars-50 | 1.20 | 3.31 | 2.50 | 1.72 | 1.43× |
| rays-100 | 0.01 | 0.49 | 0.27 | 0.11 | 11× |
| rays-1000 | 0.01 | 0.15 | 0.15 | 0.01 | 1.0× |
| npcs-10 | 0.07 | 0.58 | 0.48 | 0.22 | 3.1× |
| npcs-25 | 0.19 | 1.16 | 0.85 | 0.45 | 2.4× |
| npcs-50 | 0.38 | 2.12 | 1.54 | 0.80 | 2.1× |
| DragonFyre + pile-500 | 54.84 | 14.16 | 8.61 | 7.50 | 0.14× |

† ubODE overloaded (time dilation 0.20–0.26). Every Rapier run had time dilation 1.0.

- **At or below ubODE: 9 of 16 scenes** (13 of 16 if scenes under 1 ms get a 0.5 ms allowance).
- **kick-1000 on 2 threads** (`RapierNumThreads=2`): 13.70 ms, which meets the 15 ms target. CPU use rose only from 21.3% to 25.4% of one core.
- **Where the remaining small-scene gap is.** In kick-100, 90% of the time is inside Rapier's own step. The C# around it is only 0.18 ms. A profile showed Rapier doing more convex narrow-phase work on OpenSim's colliders than in the standalone scene (about 0.45 ms more). Which collider property causes it was not found.
- Only one run per scene; differences under about 0.1 ms are noise.

## 6. "Feel like ubODE": avatars and objects (2026-11-07)

### Avatars

Measured with a scripted avatar, Rapier's avatar walked 9.7% and flew 9.5% faster than Bullet's did in-world. The cause turned out to be Bullet, not Rapier. Every rotation update from the viewer calls `SetTranslation` with Bullet's interpolated position, which trails the real body by about 3.2 cm, so Bullet loses ground on every update. ubODE is slower again, because it divides the walk target by 1.3. The owner chose: **Rapier avatars should feel like ubODE's**. All changes are Rapier-only defaults with an INI override, so Bullet is unchanged.

| Metric | ubODE | Bullet (unchanged) | Rapier before | Rapier after |
|---|---|---|---|---|
| Walk speed, m/s | 3.149 | 3.710 | 4.069 | **3.123** |
| Fly speed, m/s | 12.594 | 14.968 | 16.385 | **12.605** |
| Fly overshoot after stopping, m | 0.25 | 1.54 | 1.78 | **0.25** |
| Slide after stopping, m | 0.061 | 0.428 | 0.374 | **0.051** |
| Time to rest, s | 0.091 | 0.364 | 0.364 | **0.091** |
| Rise walking into a 6 m wall (mean / max), m | 0.001 / 0.004 | 0.44 / 0.57 | 0.42 / 0.82 | **0.000 / 0.000** |
| Always-run on the ground, m/s | 5.116 | 4.831 | 5.298 | **5.093** |

The changes: a speed factor of 1/1.3 (`AvatarSpeedFactor`, `8f947116`). A stop and start that behave the same at any frame rate (`AvatarMotorTimeConstant` 0.0565 s, `AvatarStopTimeConstant` 0.019 s, `AvatarStopZeroThreshold` 0.7 m/s). A step must have a walkable top, so walking into a wall no longer climbs it (`AvatarStepsNeedAWalkableTop`, with a second "room to stand" probe so a shallow ledge in front of a wall is not a step). `AvatarStepHeight` is 0.5 m. Running is ×1.25, flying included, as on ubODE. Stairs of 0.15–0.3 m are still climbed; 0.5 and 0.8 m blocks are not.

### Objects

The owner then tested in Firestorm on DragonFyre. A wood box slid all the way down a hill under Rapier, and bounced when it got stuck; under ubODE it stopped. A ball rolled with more energy. There were four causes:

| Cause | Fix | Commit |
|---|---|---|
| BulletS's terrain height lookup was up to 0.57 m off on slopes, so the "under the ground" check kept lifting the box (the bouncing). | The lookup follows each engine's own surface and triangle split. **This changes Bullet too**, as a correctness fix. | `07881f6c`, `0cf69a0d` |
| BulletS multiplies two frictions (wood on terrain 0.18); ubODE uses sqrt(f1 × f2) (0.42). | `FrictionCombineGeometric`, on for Rapier. | `2a40023e` |
| BulletS has no damping; ubODE damps every body a little. | `LinearDamping` 0.0953 and `AngularDamping` 0.0247 per second for Rapier. | `95857ca7` |
| Rapier gave a ball a solid sphere's inertia; ubODE uses the bounding box's. | `PrimInertiaFromBoundingBox`, on for Rapier. | `41920f4f` |

| Test | ubODE | Rapier before | Rapier after | Bullet |
|---|---|---|---|---|
| Box on a 20° terrain hill, slide in 15 s | 0.04 m, rests | 73.4 m | **0.02 m, rests** | 55.4 m |
| Box on a 30° hill falling to +X | 53.5 m | 40.6 m, then stuck and bouncing | **48.3 m, rests** | 60.7 m |
| Ball on a 10° hill, speed after 2 s | 1.90 m/s | 2.43 | **1.91** | 2.55 |
| Ball pushed at 3 m/s, distance in 40 s | 24.5 m | 86.0 m | **24.3 m** | 58.1 m |

On rough terrain the new lookup's worst error is 0.3 mm on Rapier (was 0.118 m). The owner re-checked avatars in Firestorm and had no complaint.

## 7. The memory hunt (2026-11-07 to 2026-11-08)

### The gap

A clean A/B run on the VM (two runs each, measured 300 s after the load):

| Scene | ubODE RSS | Rapier RSS | Difference |
|---|---|---|---|
| Empty region | 178 MB | 158.5 MB | −19.5 MB |
| DragonFyre | 636 MB | 1,175 MB | **+539 MB** |
| DragonFyre + pile-500 | 662 MB | 1,202.5 MB | +540.5 MB |

RSS is the memory the program actually holds in RAM. Nearly all the extra was anonymous memory: about +280 MB of .NET heap and about +250 MB native. The 500-box pile added almost nothing, so the gap came from DragonFyre's meshes.

### What held it

A deeper investigation, using an exact copy of the bench with the same memory limits, found three holders, all caused by mesh shapes:

1. **The generic Meshmerizer cached every mesh it built: about 279 MB.** BulletS asks it not to cache, but the overload BulletS calls drops that argument. BulletS never uses that cache. ubODE has its own mesher without this bug.
2. **Rapier's native trimeshes: +255 MB.** About 149 bytes per triangle (the search tree ~95 B, the internal-edge data ~42 B). Rapier also held more triangles: 2.59 M against ubODE's 1.68 M. A mesh uploaded without a physics shape was collided as its display model, where ubODE uses its convex hull.
3. **Managed copies of every mesh's vertices and indices: 46 MB.**

The allocator was not a cause.

### The fixes

| Fix | Commit | Who it affects |
|---|---|---|
| 1. BulletS's mesh requests no longer fill the Meshmerizer's cache. | `b007f496` (+ `488e3e06` review fix) | All BulletS engines |
| 2. A mesh with no physics mesh collides as its asset's convex hulls, as on ubODE. | `cba35a50` (`MeshWithoutPhysicsMeshIsConvex`) | Rapier only |
| 3. A trimesh keeps no managed copy of its geometry; it is read back from Rapier when needed. | `061c6d9f`, `b80d2bdf` | Rapier only |
| 4. A small patch to Parry, Rapier's collision library: 4 bytes per triangle of edge data instead of ~42. | `d192befb`, `02268d3d`, `e0861b3f` (+ fix round) | Rapier only |

### The Parry edge-codes patch

BulletS builds every mesh with `FIX_INTERNAL_EDGES`, so a ball or box slides across the seams between triangles without catching. Unpatched Parry keeps a pseudo-normal per vertex and three per triangle for that. ubODE solves the same problem with a one-off preprocess (the same `dGeomTriMeshDataPreprocess` that PR 48 sped up) that keeps a few bits of edge data per triangle.

The patch (`ThirdParty/rapier/patches/parry3d-0.31.1-edge-codes.patch`, +155/−3 lines in one file) takes ODE's idea but keeps Parry's rule. Each edge's pseudo-normal is one angle about the edge, so it stores three signed 10-bit angles in one `u32` per triangle, computed once when the mesh is built. Flat seams decode exactly; the stored angles are within 0.088° of Parry's. Copying ODE's 1-bit rule literally was rejected: it would move the median contact normal by 6.8° on a curved mesh.

Measured: 156.3 → 117.9 bytes per triangle on Windows and 149.0 → 110.6 on Linux, a saving of 38.4 B per triangle. Seam behaviour is identical on flat floors and within 12 mm over 5 s on a curved one. The build scripts download Parry, check its SHA-256, apply the patch (the build stops if it doesn't apply), run the Rust tests, then build Rapier against it. On Linux, two builds of each variant are byte-identical.

### Results on the VM grid (Test region, DragonFyre, Rapier, 6 minutes after load)

| Build | RSS | Anonymous | Swap |
|---|---|---|---|
| Before the fixes (`a78eb79`) | about 1.1 GB (1.13–1.2 GB) | | |
| Fixes 1 and 2 (`488e3e0`) | 739 MB | 617 MB | 0 |
| Fixes 3 and 4 too (`4ce766d`) | **643 MB** | 520 MB | 0 |
| ubODE reference (bench) | 636 MB | 522 MB | 0 |

## 8. Latest tests (2026-11-08)

These ran on the bench copy of the VM, with the installed `4ce766d` build. The ubODE library in the bench is the PR 48 fixed build.

### NPCs

Physics ms per frame, p50, 30–90 s window (frame about 91 ms):

| NPCs | ubODE | Rapier |
|---|---|---|
| 10 | 0.07 | 0.23 |
| 25 | 0.14 | 0.44 |
| 50 | 0.29 | 0.79 |

Time dilation was 1.0 everywhere. Rapier is unchanged from Step 3 and about 3× ubODE, but even 50 NPCs use under 1% of a frame.

### Freeze and wake

DragonFyre loaded from the database on the bench region, frozen, then woken:

| | ubODE (PR 48) | Rapier |
|---|---|---|
| Region up | 6.2 s | 4.3 s |
| Settled RSS | 465 MB | 656 MB |
| Freeze | 0.005 s | 0.005 s |
| RAM while frozen (the rest in swap) | 43 MB | 107 MB |
| Web status after wake | 0.06 s | 0.06 s |
| Console after wake | 0.10 s | 0.10 s |
| Pages read back from disk in 30 s | 13,784 | 5,758 |
| Physics p50 before freeze | 0.23 ms | 0.22 ms |
| First second after wake | 1.89 ms, worst 117 ms (time dilation 0.91) | 0.59 ms, worst 51.7 ms (1.00) |
| Seconds 1–5 | 0.63 ms, one 224 ms frame | 0.46 ms, worst 1.1 ms |
| After 5 s | 0.18 ms | 0.20 ms |

After the wake, the database write worked and there were 0 log errors for both engines. Rapier wakes more smoothly: it reads back less than half as much from swap, its slowest frame (51.7 ms) comes in the first second, and from then on no frame is over 1.1 ms. ubODE's slowest frames are 117 ms in the first second and 224 ms a second or two later. Rapier does hold more memory, both frozen and settled.

Note on memory numbers: this RSS (656 vs 465 MB) was measured on the bench region loaded from the database. The 643 vs 636 MB figures in section 7 were measured differently: on the real grid's Test region, settled after an OAR load. The two pairs are not directly comparable.

## 9. Code changes

PR 50 (branch `feature/rapier-backend`) is 88 commits on top of V7 (`be8dcb13`): 98 files, +49,506 / −78 lines. Most of that is generated or vendored: `rapier.h` alone is 21,871 lines and `Cargo.lock` 6,673.

### Native library, patch and build scripts (`ThirdParty/rapier`)

- `source.env`: Rapier v0.36.1 at commit `3406750a`, Rust 1.99.1, Parry 0.31.1 with its crate SHA-256.
- `build-linux.sh OUTDIR [single|mt]` (in a `debian:12` container, glibc ≤ 2.35) and `build-windows.ps1 -OutDir DIR [-Parallel]` (static C runtime, no VC++ runtime imports).
- `include/rapier.h`, `exports.txt` (681 `r3` functions, the same for both builds), `gen-exports.sh`, `LICENSE` (Apache-2.0).
- `patches/parry3d-0.31.1-edge-codes.patch` and its test crate `edge-codes-test/`.
- Shipped in `bin/lib64`: `librapier-x86_64.so`, `librapier-mt-x86_64.so`, `rapier.dll`, `rapier-mt.dll`, with dllmap lines in `bin/OpenSim.Region.PhysicsModule.BulletS.dll.config`. Key commits: `1f8e3bfe`, `c7ab982c`, `24f78b16`, `d192befb`, `02268d3d`, `cde133b9`.

### The Rapier backend (`OpenSim/Region/PhysicsModules/BulletS/Rapier/`)

`BSAPIRapier` in seven partial files (Bodies, Constraints, Flags, Queries, Shapes, Step, Terrain), `RapierNative.cs` (P/Invoke and library choice) and `RapierWorldState.cs` (the C# tables). About 6,300 lines in all. It is built in Tasks 1–11 (`1f8e3bfe` … `c46127ff`), then hardened (`0208f798`, `b36723e2`, `11ebe249`).

### BulletS shared code

- `BSScene.cs`: selects `Rapier`, throws a clear error if it can't load, and applies engine defaults with `SetEngineDefault` unless the INI sets the parameter. It also fixes the engine-name parsing for names with a hyphen (it cut one character too many).
- `BSApiTemplate.cs`: 20 new capabilities (virtual properties). Bullet's values keep today's behaviour; Rapier overrides them.
- `BSCharacter.cs`, `BSActorAvatarMove.cs`: speed factor, time-constant motor, walkable-top step check, yaw skip, capsule sizing. All behind capabilities.
- `BSShapeCollection.cs`, `BSShapes.cs`: native cylinders, uncached mesh requests, asset hulls for meshes without a physics mesh.
- `BSParam.cs`: the new parameters below.
- `OpenSim/Region/PhysicsModules/Meshing/Meshmerizer/Meshmerizer.cs`: one read-only property (`LastMeshUsedDisplayLod`); nothing else changes in the mesher.

### Changes Bullet users will see

These are deliberate, and they fix real bugs:

| Commit | Change |
|---|---|
| `07881f6c`, `0cf69a0d` | The terrain height lookup now gives the engine's own surface (it was up to 0.57 m off on slopes). |
| `b007f496`, `488e3e06` | Mesh requests no longer fill the Meshmerizer's cache (saves memory), and a mesh made static is not left as a box. |
| `cc6dfcfd`, `ea1cf826` | An engine name that can't load gives a clear exception instead of a null-reference crash. |

The Bullet tests pin walk, fly, stop and wall behaviour to show nothing else changed.

### Rapier-only capabilities and their INI switches (`[BulletSim]`)

| Parameter | Rapier default | Bullet default |
|---|---|---|
| `FixedTimeStep` | 0.02 s | 1/60 s |
| `RapierNumThreads` | 1 (more loads `rapier_mt`) | n/a |
| `RapierSolverIterations` | 4 | n/a |
| `AvatarShape` | capsule | box |
| `AvatarSpeedFactor` | 1/1.3 | 1 |
| `AvatarMotorTimeConstant` / `AvatarStopTimeConstant` | 0.0565 s / 0.019 s | 0 (off) |
| `AvatarStopZeroThreshold` | 0.7 m/s | 0.45 m/s |
| `AvatarStepHeight` | 0.5 m | 0.999 m |
| `AvatarStepsNeedAWalkableTop` | true | false |
| `AvatarAlwaysRunFactor` / `AvatarRunFactorWhenFlying` | 1.25 / true | 1.3 / false |
| `FrictionCombineGeometric` | true | false |
| `LinearDamping` / `AngularDamping` | 0.0953 / 0.0247 per s | 0 / 0 |
| `PrimInertiaFromBoundingBox` | true | false |
| `MeshWithoutPhysicsMeshIsConvex` | true | false |

Capabilities without an INI switch: native prim cylinders, the yaw skip, the jump strength at any step length, and the terrain sample offset and triangle rule.

### Launcher

The region Physics tab and Settings/Advanced offer "Rapier (experimental)". The launcher writes `physics = BulletSim` and `[BulletSim] BulletEngine = Rapier`. It is offered only where a library ships (Linux x64, Windows x64). A stored Rapier value on a computer that can't run it shows a warning and blocks nothing else; a default of Rapier is rejected there. Commits `af9c4487`, `58c75be7`, `f3944ddf`.

### CI workflows

- `.github/workflows/rapier.yml` (new): builds both variants on Linux x64 and arm64 (Debian 12) and Windows x64. It checks the exports against `exports.txt`, the glibc version and the DLL imports, and uploads the libraries as artifacts. It runs when `ThirdParty/rapier`, a committed library or the workflow changes.
- `.github/workflows/dreamgrid-ci.yml`: Rapier tests on both runners, again with `RAPIER_TEST_THREADS=2`, plus a Rapier smoke run. The secret scan now prints file, line and rule, and `.gitleaksignore` allows the Rapier commit hash and `Cargo.lock` checksums.

## 10. Tests

### In the repo: the Rapier test project

`tests/DreamGrid.Physics.Rapier.Tests` (xunit.v3) runs BulletS on Rapier through a real `BSScene`, the way the simulator does, against the shipped libraries. Counting each `[Fact]` and each `[InlineData]` row of a `[Theory]` gives **299 test cases**, which matches the last full run (299/299).

| Class | Cases | What it covers |
|---|---|---|
| `NativeTests` | 13 | The shipped library: version, ABI check, struct sizes matching `rapier.h`. |
| `WorldAndStepTests` | 23 | Engine selection, step length defaults, INI overrides, capabilities, falling bodies. |
| `LibraryChoiceTests` | 18 | Which build loads for 1 or more threads, fallback to `rapier`, dllmap names. |
| `TerrainTests` | 8 | Heightfield placement (to 1 cm), region edges, rays, a ray right after a teleport. |
| `UpdateTests` | 6 | Update reporting with BulletSim's tolerances. |
| `CollisionTests` | 14 | Collision reporting rules, once per frame, sleeping pairs, volume detect. |
| `BodyStateTests` | 21 | Sleep, groups, materials, damping, axis factors, CCD, forces. |
| `ShapeTests` | 29 | Meshes, hulls, hull lists, scaling, native cylinders, trimesh read-back. |
| `LinksetTests` | 14 | Compound shapes and linksets built through `PhysicsActor.link`. |
| `ConstraintTests` | 10 | 6-DOF constraints, axis locks, springs, through BulletS's own classes. |
| `AvatarTests` | 26 | Walking, steps, flying, jumping, capsule size and mass. |
| `AvatarFeelTests` | 49 | Avatar feel against measured ubODE values; Bullet unchanged. |
| `ObjectFeelTests` | 29 | Boxes on slopes, rolling balls, terrain lookup, INI overrides, Bullet unchanged. |
| `MeshAssetTests` | 15 | Viewer-style mesh assets: no mesher caching, convex hulls for meshes without a physics mesh. |
| `MeshSeamTests` | 8 | Balls, boxes and avatars cross tiled mesh seams, flat and curved, with negative controls. |
| `CoverageTests` | 5 | Rarely-called interface members; none throws `NotImplementedException`. |
| `RobustnessTests` | 9 | A refused or panicking native call doesn't stop the region or leave the tables wrong. |
| `LifecycleTests` | 1 | Create, change and remove prims and linksets; Rapier's counts and C# tables return to baseline. |
| `SceneRestartTests` | 1 | A second scene in the same process reuses cached shapes safely (this crashed before the fix). |

The suite passed 299/299 on Windows x64 and on Linux x64, each with both `rapier` and `rapier_mt`.

### In the repo: Rust tests for the Parry patch

`ThirdParty/rapier/edge-codes-test` has **12 tests**. They compare the patched contact constraints with Parry's own pseudo-normals on a flat tiled grid (bit-exact), a curved mesh, creases, slivers and degenerate triangles, opposite-wound neighbours, two-sided meshes and non-manifold edges, all within 0.12°. They also check memory (at most 4.5 B per triangle), merging alone, transforms, scaling, reversal and `set_vertices`. Written test-first: against unpatched Parry, 4 of the first 8 failed. Both build scripts run them, and the build stops unless every test ran and passed.

### In the repo: launcher and smoke tests

- `RegionSettingsRulesRapierTests` (12 cases: which platforms may pick Rapier) and `RapierUnsupportedPlatformTests` (6 cases), plus additions to four existing launcher test classes. The full launcher suite passed (3,122 passed, 0 failed, after the final fixes).
- `tests/DreamGrid.Smoke` starts a real region with `--physics Rapier`. Check C8 confirms the log line `Selected bullet engine Rapier -> Rapier/0.36.1`.

### CI

`dreamgrid-ci.yml` runs the Rapier tests twice (default and `RAPIER_TEST_THREADS=2`) and the Rapier smoke test. `rapier.yml` rebuilds and checks the native libraries. Both were green on PR 50 at `4ce766dc`.

### How to run them

```bash
# Windows or Linux x64, .NET 10 SDK, from the repo root
dotnet test --project tests/DreamGrid.Physics.Rapier.Tests -c Release

# The same suite on the parallel build (rapier_mt)
RAPIER_TEST_THREADS=2 dotnet test --project tests/DreamGrid.Physics.Rapier.Tests -c Release --no-build

# Smoke test with Rapier
dotnet run --project tests/DreamGrid.Smoke -c Release -- --bin bin --keep --physics Rapier

# Rust patch tests (from ThirdParty/rapier, against an extracted and patched Parry;
# the build scripts do this for you)
cargo +1.99.1 test --release --manifest-path edge-codes-test/Cargo.toml \
  --config "patch.crates-io.parry3d.path='<patched parry dir>'"
```

On PowerShell, set the variable with `$env:RAPIER_TEST_THREADS = '2'` first. On Linux, the developer runs used .NET 10 on Ubuntu 24.04 under WSL.

### On the VM only: benches (never committed)

The benches ran on the Debian 12 test VM (2 vCPU, 1.9 GB) in an isolated copy of OpenSim with its own database. The bench scripts, OARs and the frame logger patch stayed on the VM, apart from the first standalone Rust bench, which is in `docs/superpowers/specs/rapier-bench/`. The method:

- **Scenes:** pile-100/500/1000/2000, kick-100/500/1000/2000, cars-20/50, rays-100/1000, npcs-10/25/50, and DragonFyre + pile-500.
- **Frame logger:** a bench-only patch in `Scene.Update` records physics ms per frame. It is the same for both engines.
- **Window:** 30–90 s after the scene loads, once the CPU has settled. We report p50 and p99, with one run per scene and a census of prims, scripts and agents after each run.
- **Memory:** a fresh start on a one-box region, then the OAR load, then samples at 0, 60, 180 and 300 s. Two runs per cell.
- **Start-up and freeze:** timings from the region log, a cgroup v2 freeze with pushed-out memory, and physics frame times after the wake.
- **Profiling:** bench-only timer patches, kept as diffs outside the repo.
- **After each run:** the bench was restored and checked by SHA-256. The real grid was never touched.

## 11. Conclusion

### Where Rapier wins

- **Busy scenes.** Piles are 3–8× cheaper than ubODE (pile-500: 7.6 ms against 48.4) and kicked objects up to 2.6× cheaper. Rapier never overloads in our scenes, where ubODE falls to a quarter speed at 1,000–2,000 moving prims.
- **It can use a second core.** kick-1000 drops from 19.6 to 13.7 ms with 2 threads; ubODE has no such option.
- **Start-up.** DragonFyre came up in 4.3 s against ubODE's 6.2 s (with PR 48) in the freeze test.
- **Waking.** It wakes more smoothly: 0.59 ms in the first second against 1.89 ms, and no long frame.
- **Feel.** Avatars and objects now match ubODE's numbers closely, and the work fixed a terrain lookup bug for every Bullet engine.

### Where ubODE still wins

- **Small scenes with avatars.** NPCs cost about 3× (0.79 against 0.29 ms for 50). kick-100 is 1.45× and cars-50 1.43×. Each is about 2% of the frame or less.
- **Memory.** On the real grid the two are now almost equal (643 against 636 MB). In the freeze bench Rapier held 656 against 465 MB settled and 107 against 43 MB frozen. On a small VM that matters when many regions sleep.
- **Maturity.** Content in OpenSim is tuned for ubODE, and Rapier has only had a few days of in-world use.

### What's still open

- **arm64.** The arm64 Rapier libraries are not in `bin/lib64` yet, so the launcher doesn't offer Rapier on arm64. `rapier.yml` built them as artifacts on PR 50, but they have not been copied in and committed.
- **In-world checks by the owner:** mesh floor seams, mesh doorways, a vehicle jolt, and Firestorm collision sounds.
- **Small-scene gaps.** kick-100 and cars are still slower than ubODE. The extra time is inside Rapier's narrow phase, and its cause has not been found.
- **Edge stops.** Out-of-bounds stops at region edges happen more often for kicked objects and cars than on ubODE.
- **Minor items from reviews:** an avatar has less grip on a moving prim under the geometric friction rule; a run-time `physics set` of some parameters reaches existing avatars late; and `BSParam` is process-wide, so one program running a Bullet region and a Rapier region would share avatar defaults.
- **PR 48 upstream.** It has not yet been sent to opensim-libs, and the small-triangle question in ubODE has not been tested in-world.
- **Spread of results.** Most benches were one run per scene on one small VM. 4- and 8-core machines have not been measured.

### Recommendation

The evidence supports this:

- **Ship PR 48 for everyone.** It makes mesh-heavy regions start several times faster under the default engine, with provably identical collision data.
- **Ship Rapier as an opt-in, still labelled experimental.** It is clearly better for regions with many moving physical objects, and it matches ubODE's feel and real-grid memory. Its small-scene costs are tiny in absolute terms.
- **Keep ubODE as the default** until the owner's in-world checks pass, the arm64 libraries ship, and Rapier has run on real regions for a while. Avatar-heavy, quiet regions gain nothing from switching today.
- **Revisit the default** after a few weeks of real use, and after measuring on a machine with more cores.
