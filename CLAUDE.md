# CLAUDE.md — parallel-qemu/

This is a **submodule** of the QFlex simulator. The parent repo is at `..`; its
[CLAUDE.md](../CLAUDE.md) explains the overall pipeline and how this binary is
staged into per-experiment `run/` directories. This file documents only what's
specific to *parallel-qemu/* as currently checked out here.

## What this submodule is

A PARSA-EPFL fork of upstream QEMU (aarch64-softmmu target). Built **without**
`--enable-libqflex` — this is the "fast" QEMU, distinct from the timing fork at
[../qemu/](../qemu/) (no `middleware/` directory exists here). Configure line
(from the parent's [../build](../build) script): `./configure
--target-list=aarch64-softmmu --disable-gtk --enable-capstone`. No QFlex-private
configure/meson flags — this fork's delta from upstream is plain source changes,
not a build-flag-gated feature.

> This file documents only the QFlex-specific delta from upstream QEMU. For
> everything else, upstream's own `docs/` and `README.rst` apply.

## Role in QFlex

Used for the emulation and functional-warming stages: boot the guest, install/
configure the workload, snapshot it, then replay the workload with the
[WormCacheQFlex](../WormCacheQFlex/) plugin attached to keep long-term
microarchitectural state (caches, TLBs, branch predictor) warm while emitting
per-sampling-unit snapshots.

After build, the parent stages this binary at
`<parent>/parallel-qemu-saved/build/qemu-system-aarch64` (Dockerfile
`parallel-qemu-build` stage) and `set_up_folders()` symlinks it into
per-experiment `run/` as the **unprefixed** `qemu-system-aarch64` — see
[../commands/config.py](../commands/config.py) (`run_files` list in
`set_up_folders`). The `vanilla-` prefixed binary in `run/` is the *other* fork
([../qemu/](../qemu/)), the timing one.

## What's QFlex-specific here

### gem5 checkpoint generation (`migration/savevm.c`, `gdbstub/gdbstub.c`)

Recent commits on this fork add the machinery behind the `.gem` architectural
checkpoint bundle referenced throughout `docs/gem5_conversion/`:

- A new QEMU CLI option `-convert-to-gem5-chkp <tag>` and matching HMP command
  `convert-to-gem5-chkp` ([qemu-options.hx](qemu-options.hx),
  [hmp-commands.hx](hmp-commands.hx), [softmmu/vl.c](softmmu/vl.c)): loads VM
  snapshot `<tag>` and calls `generate_gem5_checkpoint()`
  ([migration/savevm.c:3183](migration/savevm.c), declared in
  [migration/savevm.h](migration/savevm.h)), writing output into `<tag>.gem/`.
- `generate_gem5_checkpoint()` is also invoked inline from the normal `savevm`
  path via a `generate_gem5_chkpt` flag
  ([migration/savevm.c:3496](migration/savevm.c)) — this is what lets `qflex fw
  --emit-gem` produce the `.gem` bundle at snapshot time instead of requiring a
  separate conversion pass later.
- The checkpoint dump covers architectural state gem5 needs to restore from:
  registers (via extensions to [gdbstub/gdbstub.c](gdbstub/gdbstub.c)), disk
  device info, and memory — added incrementally across the last several commits
  (`git log --oneline`: "Added register dumping...", "Added disk device info
  dumping...", "Added feature to savevm snapshot to dump memory...").
- Newest commit adds `plugins/pf_api.c` ("ParaFlex's API for QEMU" — ARM-only,
  `#ifndef CONFIG_USER_ONLY`), a plugin surface for things QEMU doesn't
  natively expose (savevm callback hook `pf_savevm_cb`, branch-resolution
  callback `pf_br_cb`); the latest addition is a miscregs plugin used for TLB
  checkpointing.

This is the actual implementation behind the "architectural conversion" layer
described in `docs/gem5_conversion/project_progress.md` — read that doc for the
methodology, this file for where the code lives.

### WormCacheQFlex plugin loading

Loaded via the standard (unmodified) QEMU `-plugin` API — no QFlex-private
plugin extension for this. Actual invocation strings, from the parent's
`commands/*.py`:

```
# functional warming (commands/functional_warming.py)
-plugin ../lib/libworm_cache.so,{plugin_arg_string}

# initialize (commands/init_warm.py) — mode=pure_fill, cold-fill warming
-plugin ../lib/libworm_cache.so,mode=pure_fill,prefix=init{fallback_plugin_arg}{collect_gem5_bbl_btb_arg}

# test-worm (commands/test_worm.py) — mode=normal, no snapshots
-plugin ../lib/libworm_cache.so,mode=normal{branch_trace_opt}{tage_decision_trace_opt}{collect_gem5_bbl_btb_opt}
```

See [../WormCacheQFlex/CLAUDE.md](../WormCacheQFlex/CLAUDE.md) for what the
plugin does with these args (modes, checkpoint format).

## Build

Driven from the parent repo, not this submodule's own Makefile:

```sh
./build q release     # or: ./build q debug
```

(`./build docker` builds this as the `parallel-qemu-build` stage of the
top-level [../Dockerfile](../Dockerfile), which bind-mounts this directory and
persists only `build/` + `pc-bios/` into `parallel-qemu-saved/`.) There is no
`parallel-qemu`-specific target in the parent's `Makefile` — that file only
drives the docs site; the actual build path is `../build` + the Dockerfile
stage.

## Conventions and gotchas

- **All recent commits are PARSA-specific and gem5-oriented.** `git log
  --oneline` on this checkout is short (7 commits from `d3b74a6` "Initial commit
  on develop branch") and entirely about savevm/gem5-checkpoint and TLB-plugin
  work — don't expect a PDES/multi-node networking stack here; none exists in
  this checkout (`net/` has no PDES files). If you've seen references to
  `net/pdes-*.c` or multi-node elsewhere, that's a different, unmerged branch
  line, not present in this repo state.
- **No middleware, no libqflex here.** If you're looking for the QEMU↔Flexus
  IPC shim, that's [../qemu/middleware/](../qemu/middleware/), not this
  submodule.
- **`.gem` bundles are large.** Because `generate_gem5_checkpoint()` dumps full
  memory + register + disk state, `--emit-gem` during `fw` trades disk space for
  avoiding a later lazy-conversion pass — see the parent's
  `docs/gem5_conversion/qflex_cli_guide.md` for the tradeoff.

## See also

- [../CLAUDE.md](../CLAUDE.md) — qflex root: overall pipeline, `ExperimentContext`, build commands.
- [../WormCacheQFlex/CLAUDE.md](../WormCacheQFlex/CLAUDE.md) — the Rust plugin this QEMU loads via `-plugin` during functional warming.
- [../qemu/CLAUDE.md](../qemu/CLAUDE.md) — the *other* QEMU fork (timing), built with libqflex.
- [../flexus/CLAUDE.md](../flexus/CLAUDE.md) — the Flexus timing model (not loaded here; this fork only does emulation and functional warming).
