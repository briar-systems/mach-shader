# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.0] - 2026-12-29

### Added
- `shader.math` now rounds `f32` values and two-, three- and four-lane vectors. `round_even` rounds to nearest with ties to even, `round` rounds to nearest with implementation-defined ties, and `trunc` rounds toward zero ([#71](https://github.com/briar-systems/mach-shader/issues/71)).

### Fixed
- The conformance shaders no longer introduce extra instructions from conversions and vector construction on Mach 8.27. The exact instruction checks now cover `shader.math` in both debug and release ([#72](https://github.com/briar-systems/mach-shader/issues/72)).

## [0.7.1] - 2026-12-11

### Changed
- Requires mach 8 (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8` in the library and `conform`, and the generators are documented against mach 8. The `mach.lock` ignore is gone, since mach has no lock file. The API is unchanged.

## [0.7.0] - 2026-11-27

### Added
- `shader.compare`, `shader.logic` and `shader.vector`: three modules of the core SPIR-V instructions no operator writes. `shader.compare` holds the greater-than comparisons, ordered not-equal, the unordered relations, `is_nan` and `is_inf`, each giving 1 or 0 per lane where a comparison operator on vectors gives a mask. `shader.logic` holds the logical instructions, which evaluate both operands and branch on nothing, `all` and `any` over a vector's lanes, and `select`. `shader.vector` holds `shuffle` over every mix of lane counts, and a lane read or written at a run-time index.
- `shader.math`: `count_ones`, `ldexp` with its integer exponent, the derivatives `dpdx`, `dpdy` and `fwidth` with their fine and coarse forms, which exist in a fragment stage only, `rem` (the driver's `OpFRem`, not the exact `%`), `scale_*`, a vector scaled by a scalar, `reverse_bits`, `insert_bits` and `extract_bits`, and `add_carry` and `sub_borrow`. `shader.math` has 357 entries.
- `shader.texture`: the subpass inputs `SubpassInput`, `ISubpassInput`, `USubpassInput` and `SubpassInputMS` with `subpass_load*`. A subpass input binds through `#[gpu.storage]` beside `#[gpu.attachment(index)]`, and only a fragment stage reaches it. `image_of_*` gives the image a combined handle is built over, for the twelve combined shapes.
- `shader.sync`: `terminate_invocation`, which ends a fragment's invocation.
- `tools/gencore.py` writes `shader.compare`, `shader.logic`, `shader.vector` and their conformance shaders from one table each. `tools/instcheck.py` replaces `mathcheck.py` and requires every declaration of those modules and of `shader.math` to have its own instruction in the built module at both optimization levels.

### Changed
- **Breaking: requires mach 7.** Both manifests declare `mach = "^7"`, and CI and CD seed mach v7.0.0 (#59). Every declaration names its instruction with `#[intrinsic]`, the shaders bind and stage through the `#[gpu.*]` decorators, and handle operands are written as literals. The manifests state `arch`, `sys` and `abi`, the `vulkan` system with the `shader` ABI, `optimize` in place of `opt`, and a `module` artifact for each conformance shader. Device features are named by the SPIR-V capability they enable.
- readme: The dependency stanza declares `version = "^0.7.0"`, the shader-only note shows the link refusal mach 7 gives a native caller, and the generators' floor is stated as mach 7.0.0.

### Fixed
- The generators read the compiler version from `mach --version`, so they run under mach 7.1 and newer, whose `mach info` prints an aligned table (#60).

## [0.6.0] - 2026-10-02

### Added
- `shader.texture`: the signed-format storage images `IStorageImage2DR32i` and `IStorageImage2DR64i`, with `image_read_*`, `image_write_*`, `image_size_*` and `image_texel_*`, which mach 6.10 declares over a signed sampled type (#50).
- `shader.math`: `modf` and `frexp` at every float width, `frexp` storing its exponent through an `i32` of the value's lane count, and the integer GLSL.std.450 rows, scalar and 2, 3 and 4 lanes, each lowering to the instruction of its signedness. `abs`, `sign` (signed only), `min`, `max` and `clamp` cover 16-, 32- and 64-bit integers, and `find_lsb` and `find_msb` 32-bit only, the one width GLSL.std.450 defines the bit scans on. An integer entry names its type, `min_i32` or `min_u64_3`. `shader.math` has 254 entries (#50).
- `conform_frag` is generated from the `shader.math` declarations by `tools/genmath.py --conform`, so it calls every entry with distinct operands, and `tools/mathcheck.py` requires the built module to hold one instruction per entry, keyed by instruction set, name and types (#51).

### Changed
- **Breaking: requires mach 6.10** (#50). Both manifests declare `mach = "^6.10"`, and CI and CD seed mach v6.10.0.
- readme: The dependency stanza declares `version = "^0.6.0"`.

## [0.5.0] - 2026-10-01

### Added
- The compute surface of mach 6.9 (#48), each entry a bodyless `#[op]` declaration:
  - `shader.sync`: the `SCOPE_*` and `SEMANTICS_*` operand constants, `control_barrier`, `memory_barrier`, and the wrappers `workgroup_barrier`, `storage_barrier`, `image_barrier` and `subgroup_barrier`, whose constant operands reach the instruction at O0 and O2.
  - `shader.atomic`: every SPIR-V atomic over `u32`, `i32`, `u64` and `i64`, and load, store, exchange, add, min and max over `f16`, `f32` and `f64`, each entry suffixed with its type. Generated by `tools/genatomic.py`.
  - `shader.subgroup`: the `OpGroupNonUniform*` families over `u32`, `i32` and `f32`, with the `GROUP_*` operations and `QUAD_SWAP_*` directions. Generated by `tools/gensubgroup.py`.
  - `shader.texture`: storage images (`StorageImage*`, and the atomic formats `*R32f`, `*R32ui`, `*R64ui`; signed formats wait on mach#4377) with `image_read_*`, `image_write_*`, `image_size_*` and `image_texel_*`; uniform and storage texel buffers; `sample_lod_*` and `sample_grad_*`, the explicit-lod samples a compute stage reaches; depth images with `combine_depth_*`, `sample_compare_*`, `sample_compare_lod_*` and `gather_compare_*`; `gather_*`, `fetch_*`, `size_*` and `levels_*`; the `FORMAT_*`, `IMAGE_OPERANDS_*` and remaining `OpTypeImage` operand constants.
- Conformance shaders for each group (`conform_atomic_comp`, `conform_image_comp`, `conform_sample_frag`, `conform_sync_comp`, `conform_subgroup_comp`), built at O0 and O2 and validated against `vulkan1.3` as well as plain SPIR-V. `tools/opcheck.py` requires every declared instruction to be called and emitted.

### Changed
- **Breaking: requires mach 6.9** (#48). Both manifests declare `mach = "^6.9"`, and CI seeds mach v6.9.0. Every `image` handle takes the 7th operand, its format, `FORMAT_UNKNOWN` for the sampled images, since mach 6.9 no longer accepts the 6-operand form.
- readme: The dependency stanza declares `version = "^0.5.0"`.

## [0.4.0] - 2026-09-26

### Changed
- **Breaking: requires mach 6** (#42). `mach.toml` and `conform/mach.toml` declare `mach = "^6"` where they declared `^5.3`, so a consumer of shader must move to mach 6 with it. The declarations are unchanged. The library has no std dependency and no tests, so nothing else moves. CI seeds mach v6.0.0.
- readme: The dependency stanza declares `version = "^0.4.0"`, and the requirement line names mach 6.

## [0.3.2] - 2026-09-25

### Changed
- chore: the library entry moves from `src/lib.mach` to `src/lib/shader.mach` (#38), named after the artifact as across the family (briar-systems/.github#107). Its full module path is now `shader.lib.shader` where it was `shader.lib`. A bare `use shader;` binds it as before, and `shader.math` and `shader.texture` are unchanged.

## [0.3.1] - 2026-09-25

### Changed
- Requires Mach 5.3. Both manifests declare `mach = "^5.3"`, which silences the compiler-range warning (#28).
- Copyright is attributed to Briar Systems LLC (#26).

## [0.3.0] - 2026-09-16

### Changed
- Requires Mach 5.0. The manifests use the 5.0 schema (#5).
- `src/math.mach` is laid out by `mach fmt`, and `tools/genmath.py` pipes its output through `mach fmt -` (#7).
- `tools/genmath.py` requires mach 5.1.0 and says so when the compiler is older (#14).
- CI runs the family's shared tiered workflow and ends in a `gate` job (#7, #10).

### Added
- CHANGELOG.md and a written release process (#13).
- `tools/texcheck.py`: CI asserts that every declared image shape is sampled and combined in `conform_tex_frag`, which now calls every `combine_*` (#15).

## [0.2.0] - 2026-08-09

### Added
- `shader.texture`, which declares the image, sampler and combined-sampler handles a shader binds, plus `combine_*` (`OpSampledImage`) and `sample_*` (`OpImageSampleImplicitLod`) for each shape (#2).
- `conform_tex_frag`, a conformance shader that binds and reads each declared handle shape.

### Changed
- **Breaking:** the `#[spirv_op(set, name)]` decorator is now `#[op(target, set, name)]` on every declaration, following mach#2888.

## [0.1.0] - 2026-08-08

### Added
- `shader.math`: 134 bodyless declarations over `f32`, `f32x2`, `f32x3` and `f32x4`. Each one lowers to a single SPIR-V instruction: a `GLSL.std.450` `OpExtInst`, or core `OpDot` for `dot_*`.
- The width-carrying naming rule: scalar entries take the plain name, and vector entries end in their lane count (`sqrt_3`, `dot_3`, `cross_3`).
- `tools/genmath.py`, which generates `src/math.mach`, and `conform/`, the conformance shader CI validates with `spirv-val`.

[Unreleased]: https://github.com/briar-systems/mach-shader/compare/v0.8.0...main
[0.8.0]: https://github.com/briar-systems/mach-shader/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/briar-systems/mach-shader/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/briar-systems/mach-shader/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/briar-systems/mach-shader/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/briar-systems/mach-shader/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/briar-systems/mach-shader/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/briar-systems/mach-shader/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/briar-systems/mach-shader/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/briar-systems/mach-shader/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/briar-systems/mach-shader/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/briar-systems/mach-shader/releases/tag/v0.1.0
