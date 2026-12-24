# NSMBWCompiled Optimization Handoff Notes

Last updated: 2026-12-23
Fork: `origin` = `https://github.com/Tacitts/NSMBWiicompiled.git`
Upstream: `upstream` = `https://github.com/ral1009/NSMBWiicompiled.git` (base commit `ca7d037`)

---

## 1. Completed Work & Open PRs

Both optimization PRs were built cleanly on separate branches directly off `upstream/main` (`ca7d037`), audited, and benchmarked on Windows 11 (Ryzen 5 5600, RTX 4060 Ti).

### PR #40 — Memory & Binary Size
- **URL:** https://github.com/ral1009/NSMBWiicompiled/pull/40
- **Branch:** `perf/memory-and-binary-size` (commit `383debe`)
- **What it does:**
  - Switches `MEM1`/`MEM2` guest memory mapping to lazy page-commit / smaller backing footprint where appropriate and trims redundant runtime allocations.
  - Shrinks Dawn/Aurora runtime RAM overhead and release DLL codegen bloat (`NsmbwProduct.cmake` / `memory.h`).
- **Measured results:**
  - Warm steady-state Private RAM: `1,258.6 MiB -> 323.3 MiB` (**-74.3%**)
  - Cold boot RAM: **`>1.3 GiB` lower**
  - Warm prewarm: `7.2 s -> 0.1 s`
  - Release `NSMBWCompiled-E1.dll` size: `262.19 MiB -> 92.67 MiB` (**-64.7%**)

### PR #41 — Dynamic GX Shaders (Zero-Stutter / Pipeline Deduplication)
- **URL:** https://github.com/ral1009/NSMBWiicompiled/pull/41
- **Branch:** `perf/dynamic-gx-shaders` (commit `1ea271f`)
- **What it does:**
  - Moves per-draw **vertex layout/format** (`vtxStride`, `mtx_idx_off`, `vtx_attr_desc` for offset/stride/frac/direct-or-indexed/compType/endianness/cnt/NBT3), **fog** (`fogType`, `fogRangeAdjust`), and **alpha compare** (`comp0`/`comp1`/`op`/`ref0`/`ref1`) into the per-draw uniform buffer.
  - Keeps only attribute presence + NBT flag and an alpha-compare enabled bit in `ShaderConfig` (so opaque draws still emit no `discard` and retain hardware Early-Z, and `shader_info.cpp` matrix compaction stays unchanged).
  - Replaces ~320 lines of per-format WGSL fetch helpers with compact loop-based loaders (`load_bytes_buf`, `dyn_load_vec3`, `dyn_load_color`) to avoid DXC HLSL/DXIL code explosion.
  - Zeroes unused `colorChannels` and canonicalizes inactive fixed-function pipeline tail state (`depthFunc`, `pixelFmt`, inactive blend factors/logic op, `dstAlpha` presence bit).
  - Fixes `calculate_last_vtx_size()` to mark `stateDirty = true` on `GXVtxFmt` switches so consecutive draws with different vertex formats never merge into the wrong uniform.
  - Bumps `GXPipelineConfigVersion` `19 -> 20` and auto-migrates legacy v19 GX recipes in both `seed_pipeline_cache()` and `migrate_legacy_gx_pipelines()` so existing v19 caches upgrade seamlessly with no re-collection required.
- **Measured results (vs. `upstream/main` `ca7d037`):**
  - Prewarmed GX pipelines: `1,954 -> 582` (**-70.2%**)
  - **D3D12 cold prewarm:** `44.7 s -> 5.6–6.6 s` (**~7–8× faster**)
  - **D3D12 cold peak Private RAM:** `3,178.5 MiB -> 946.5 MiB` (**-2.23 GiB / -70.2%**)
  - **D3D12 warm prewarm:** `0.8 s -> 0.1 s` (100% cache hit rate), RAM `665.5 -> 423.0 MiB` (**-36.4%**)
  - **D3D12 `dawn_cache.db`:** `47.4 MiB (6,651 blobs) -> 11.2 MiB (1,466 blobs)` (**-76.4%**)
  - **Vulkan cold prewarm:** `5.6 s -> 4.7 s`, cold peak RAM `3,008.2 -> 938.8 MiB` (**-2.07 GiB**)
  - **Vulkan warm prewarm:** `1.0 s -> 0.3 s`, RAM `566.8 -> 430.6 MiB` (**-24.0%**), `dawn_cache.db` `22.6 -> 8.4 MiB` (**-62.8%**)
- **Also open from earlier:** PR #39 (`fix/launcher-check-bundled-version-dll`).

---

## 2. Setting Up on the Other Computer

### Prerequisites
1. **Toolchain:** LLVM-MinGW (`x86_64-w64-windows-gnu`, `clang 23+`) installed at e.g. `C:\llvm-mingw\bin`, plus `cmake`, `ninja`, `python` (3.12+), `.NET 8/9 SDK`, `gh` CLI.
2. **Clone / fetch your fork:**
   ```powershell
   git clone https://github.com/Tacitts/NSMBWiicompiled.git NSMBWiicompiled-src
   cd NSMBWiicompiled-src
   git remote add upstream https://github.com/ral1009/NSMBWiicompiled.git
   git fetch --all
   ```
3. **NSMBW symbol maps (gitignored):**
   ```powershell
   git clone https://github.com/NSMBW-Community/NSMBW-Maps.git NSMBW-Maps
   ```
4. **Extract USA Rev 1 (`SMNE01` rev 1) disc assets (gitignored — NEVER commit):**
   - Put extracted disc `DATA` somewhere local (e.g. `..\disc\DATA`).
   - Unpack game code into `NSMBW-Versions\E1` via `projects\nsmbw\tools\unpack_game_code.py`.
   - Build translator CLI (note the NuGet audit workaround for `YamlDotNet 15.1.2`):
     ```powershell
     dotnet build translator/Translator.Cli/Translator.Cli.csproj -c Release -p:NuGetAudit=false
     ```
   - Generate `generated_nsmbw-E1/` and configure `build_release-E1` (Ninja + LLVM-MinGW, Release).
5. **Build `NSMBWCompiled`:**
   ```powershell
   $env:PATH = "C:\llvm-mingw\bin;$env:PATH"
   cmake --build build_release-E1 --target NSMBWCompiled
   ```
   *(First full build takes ~3 min; Aurora-only incremental rebuilds take ~5 s.)*

### Safe Isolated Testing & Benchmarking
- **Never test against your real `Config.toml` or save.** Always copy `NSMBWCompiled.exe`, `*.dll`, `dsp_coef.bin`, `initial_pipeline_cache.db`, `initial_texture_preload.txt`, and `wii_bootstrap/` into a temp folder with an empty `portable.txt` and a `UserData\Config.toml` (written **without UTF-8 BOM** — use `[System.IO.File]::WriteAllText`, NOT PowerShell `Set-Content -Encoding UTF8`!).
- Sample `UserData\Config.toml`:
  ```toml
  [video]
  display_mode = "windowed"
  graphics_api = "d3d12" # or "vulkan" or "auto"
  skip_unready_pipelines = true
  disable_copy_filter = true

  [paths]
  dvd_root = 'C:\path\to\disc\DATA'
  ```
- Automated self-test to World Map (scene `3`) or Stage (scene `5`):
  ```powershell
  $env:NSMBW_AUTO_PRESS_SELFTEST = "1"
  $env:NSMBW_AUTO_PRESS_STOP_SCENE = "3"
  ```
- Screenshot capture: `powershell -ExecutionPolicy Bypass -File projects/nsmbw/tools/burst.ps1 -ProcId <pid> -OutPrefix <path> -Count 1 -IntervalMs 10`.
- Before any commit/PR, always run:
  ```powershell
  python -I projects/nsmbw/tools/va_codemod.py --check
  python -I projects/nsmbw/tools/va_codemod.py --shared --check
  ```

---

## 3. Optimization Roadmap — What to Tackle Next

Ranked by player-visible impact vs. risk:

1. **Stack PR #40 + PR #41 on a local integration branch (verification / measurement)**
   - Merge both branches locally to measure the combined warm/cold RAM and startup time (expected: ~200–250 MiB warm RAM, <6 s cold D3D12 prewarm, ~93 MiB DLL). Do **not** merge them into PR #40 or PR #41 — keep upstream PRs independent.

2. **Next Zero-Stutter / Shader Deduplication Tier (only if profiling shows remaining hitches)**
   - In the remaining 582 GX pipelines, inspect what still splits shaders (`initial_pipeline_cache.db` after v20 canonicalization):
     - **TEV swap tables (`tevSwapTable`):** if many pipelines differ only by swap swizzles, can be packed or left as-is depending on hit count.
     - **Konst color/alpha selectors (`kcSel` / `kaSel`)** or **unused texgen/stage tails**: check with a quick Python audit over the 582 v20 blobs in `pipeline_cache.db` before touching anything.
     - **Background prewarm priority / async pipeline cache refresh:** check if any worlds 2–9 shaders are missing from `initial_pipeline_cache.db` and if `merge_pipeline_cache.py` should be refreshed once v20 merges.

3. **Per-Frame CPU & GPU Overhead (higher FPS / lower CPU on laptops & Steam Deck)**
   - **Per-draw uniform buffer staging & upload (`shader_info.cpp`, `command_processor.cpp`):**
     - Audit `pack_dynamic_vertex_layout` — it currently loops `GX_VA_PNMTXIDX..GX_VA_TEX7` on every unmerged draw even when `vtxDesc`/`vtxFmts`/`arrays` haven't changed! Caching the packed `(vtxStride, mtxIdxOff, attrDesc)` per `GXVtxFmt` (invalidated when `vtxDesc`/`vtxFmts`/`arrays` change) turns that loop into a single 64-byte `memcpy`.
     - Check `Fog` upload size (96 B zeroed per draw when fog is off) and whether uniform buffer write volume shows up in Tracy/profiling.
   - **Texture validation & hashing (`gx.cpp`):**
     - Profile `resolve_static_texture` / `digest_source_bytes` / `guest_write_generation` during World Map and busy stages (`AURORA_LOG_TEXTURE_STATS`).
   - **Draw-call merging & bind group cache (`command_processor.cpp`, `gx.cpp`):**
     - Profile draw counts and `g_mergedDrawCallCount` per frame on heavy stages & World Map.
     - Check `resolve_pipeline_state` memo hit rate and `build_bind_groups` cache hit rate (currently 1024-entry direct-mapped).
   - **Frame interpolation (`frame_interpolation` at 100/120/180 Hz):**
     - Benchmark with `NSMBW_LOG_INTERP=1` to check pacing and interpolation CPU cost on World Map & stages.

4. **Translator / Codegen & Launch Speed**
   - Profile guest CPU hot functions (indirect dispatch overhead, `dylink`/REL dispatch, heavy game loops) and compiler flags (`-O3`, ThinLTO, PGO) for low-end CPUs without regressing the PR #40 binary-size win.

---

## 4. Important Gotchas Learned in This Session

- **DXC inlining trap in WGSL:** Never use a big nested `switch (comp_type) { if (cnt==1)... if (cnt==2)... }` inside a vertex fetch helper called per attribute. DXC inlines all of it per attribute and blows up vertex DXIL blobs from `~6 KiB` to `100–140 KiB` (turning 6s prewarm into >75s). Keep dynamic vertex fetch as a single tight `for (var c = 0u; c < cnt; c++)` loop using a single `load_bytes_buf` helper.
- **Release builds skip Dawn validation (`NDEBUG`):** Any WGSL syntax/layout error or invalid binding still crashes/logs via Tint/Dawn error callbacks in `nsmbw_data/NSMBWCompiled.log` — always inspect the log after any shader or uniform change.
- **PowerShell 5.1 UTF-8 BOM breaks `toml11`:** Always write `Config.toml` with `[System.IO.File]::WriteAllText(...)` instead of `Set-Content -Encoding UTF8`.
- **Keep PRs focused and clean:** Never push personal notes, `build*/`, `generated_nsmbw*/`, `NSMBW-Maps/`, `NSMBW-Versions/`, or disc files to PR branches.
