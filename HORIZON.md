# Horizon fork (`brutaldeluxe82/blood`)

This repository is Olly's fork of [`anomalyco/blood`](https://github.com/anomalyco/blood).
The **only** fork work is the native Nintendo Switch target `horizon-arm64` on branch
`feature/horizon-arm64`. Keep `dev` untouched (it mirrors `origin/dev`); never commit on `dev`.
Upstream is the remote `upstream` (`anomalyco/blood`, default branch `dev`).

Consumers live in `/home/olly/src/nsw` and build against the pinned toolchain at
`~/.blood/toolchains/v0.0.26-horizon/` (`blood` + sealed `std-store/`). The directory name is the
stable local pin used by game Makefiles; the binary inside reports the upstream version of the
checkout it was built from.

## What the port adds and why

Blood targets Linux, macOS, Windows, WebAssembly and Android. The Switch is a Horizon OS / newlib
target with libnx and deko3d, not a POSIX environment, so the port adds:

- **Target plumbing** — `horizon-arm64` / triple `aarch64-unknown-horizon` (machine profile
  `Aarch64Horizon`, OS tag `4` / `TargetOsKind.Horizon`, `ParsedEnv.Horizon`, newlib errno
  `__errno`, `.nro` artifact suffix, `@target(os = "horizon")`). Clang emits AArch64 objects.
  Documented in `docs/targets.md`.
- **Link seam** (`compiler/drive_core/toolchain/link_horizon.blood`) — links the Clang objects with
  devkitA64 GCC/newlib and libnx (`switch.specs`, `-ldeko3dd -lm -lnx`), packages with
  `nacptool` + `elf2nro` into a homebrew `.nro`, links `--emit staticlib` archives, and embeds a
  RomFS directory from `BLOOD_HORIZON_ROMFS`.
- **Standard library runtime/OS support** — newlib-based `std/rt/*` (mem, buf, libc, cstr, futex,
  slab, guard, sync pooling, threads), POSIX-surface adaptations in `std/os/*` and `std/sys/*`
  (fs, paths, stat, dir, net, dns, poll backend, host, thread), and `std/sys/horizon.blood` for
  Switch services beyond POSIX (controller rumble/npad state, applet CPU boost/mode, battery,
  master volume).
- **Probe apps** — `apps/{device,fs,net,poll,pool,sync,thread}probe/` are small on-console
  exercises of the new runtime and link path; the verification gate builds them into `.nro`s.

## Shared/upstream files this branch touches (conflict scope)

These 73 upstream files are modified by the fork; a rebase conflict can only come from this list
(the 16 new files below are fork-only and never conflict unless upstream adds the same path):

```
docs/targets.md
compiler/check/sig/node/ty.blood
compiler/codec/tests/codec_lang_target_tests.blood
compiler/codegen/c_ffi.blood
compiler/codegen/runtime_sigs.blood
compiler/codegen/runtime_sigs_tests.blood
compiler/codegen/target_profile.blood
compiler/def.blood
compiler/drive/build/targets.blood
compiler/drive/build/targets_tests.blood
compiler/drive_core/host.blood
compiler/drive_core/link_policy.blood
compiler/drive_core/target.blood
compiler/drive_core/target_tests.blood
compiler/drive_core/toolchain/android_ndk.blood
compiler/drive_core/toolchain/link_apple.blood
compiler/drive_core/toolchain/link_exec.blood
compiler/drive_core/toolchain/link_toolchain.blood
compiler/drive_core/why_summary.blood
compiler/drive_core/workspace/native_link.blood
compiler/emit/cc/flags.blood
compiler/emit/direct/receipt/verify.blood
compiler/llvm/crash_trace_tests.blood
compiler/llvm/crypto/sha256.blood
compiler/llvm/ir.blood
compiler/llvm/llvm_crash_unwind.blood
compiler/llvm/llvm_rt_glue.blood
compiler/llvm/llvm_rt_prelude.blood
compiler/llvm/llvm_rt_sigs_tests.blood
compiler/llvm/llvm_unit_entry.blood
compiler/llvm/llvm_unit_rt.blood
compiler/llvm/runtime/export_frame.blood
compiler/llvm/runtime/libc.blood
compiler/llvm/runtime/sigs.blood
compiler/llvm/simd/movemask.blood
compiler/llvm/target_profile_tests.blood
compiler/print/items_tests.blood
compiler/prove/bir/op_types.blood
compiler/query/close/target_prune_tests.blood
compiler/resolve/items_more.blood
compiler/resolve/items_more_tests.blood
std/os.blood
std/os/errno_gen.blood
std/os/fd.blood
std/os/fd/dir.blood
std/os/fd/limits.blood
std/os/fd/paths.blood
std/os/net.blood
std/os/poll.blood
std/os/unix.blood
std/os_tests.blood
std/rt/buf.blood
std/rt/cstr.blood
std/rt/futex.blood
std/rt/guard.blood
std/rt/libc.blood
std/rt/mem.blood
std/rt/slab.blood
std/rt/sync.blood
std/rt/sys.blood
std/rt/thread.blood
std/sys/README.md
std/sys/dns.blood
std/sys/fs.blood
std/sys/fs/os.blood
std/sys/fs/stat.blood
std/sys/fs/tree.blood
std/sys/host.blood
std/sys/net.blood
std/sys/net_tests.blood
std/sys/poll.blood
std/sys/poll/backend.blood
std/sys/thread.blood
```

Fork-only files:

```
compiler/drive_core/toolchain/link_horizon.blood
std/sys/horizon.blood
apps/deviceprobe/{main,package}.blood
apps/fsprobe/{main,package}.blood
apps/netprobe/{main,package}.blood
apps/pollprobe/{main,package}.blood
apps/poolprobe/{main,package}.blood
apps/syncprobe/{main,package}.blood
apps/threadprobe/{main,package}.blood
```

## Update workflow

Work in `/home/olly/src/blood` on `feature/horizon-arm64`, with a clean working tree.

1. **Fetch + rebase onto upstream.** From `/home/olly/src/nsw`:

   ```sh
   mise run blood-rebase        # git fetch upstream && git rebase upstream/dev
   ```

   Manual equivalent:

   ```sh
   git -C ~/src/blood fetch upstream
   git -C ~/src/blood rebase upstream/dev
   ```

   If a conflict occurs, resolve it inside the files listed above (usually keeping the upstream
   change and re-adding the Horizon arm/variant), then `git rebase --continue`. If it cannot be
   resolved cleanly, `git rebase --abort` returns to the pre-rebase commits.

2. **Rebuild and verify the pinned toolchain** (staged, verified, atomic swap):

   ```sh
   mise run blood-toolchain     # stages, builds release compiler, seals std-store, verifies, swaps
   ```

   `mise run blood-toolchain` keeps the old `~/.blood/toolchains/v0.0.26-horizon` as a backup
   until the installed toolchain passes the gate, then removes the backup. Use
   `BLOOD_TOOLCHAIN_NO_SWAP=1` to stage/verify without installing. Set `HORIZON_GATE_SKIP_PROJECTS=blood-nro`
   if a game project is mid-refactor and cannot build yet.

3. **Run the verification gate:**

   ```sh
   mise run blood-verify
   ```

   This runs host `blood check` + `blood test` on a tiny package, builds every
   `~/src/blood/apps/*probe` app to a `.nro` with `--target horizon-arm64` (checking the `NRO0`
   magic), and runs `make -B` in every project listed in `~/src/nsw/tools/gate-projects.txt`
   (currently `blood-nro`). Add new games/apps to that file to include them.

   One-shot (does 1, 2 and 3 in order):

   ```sh
   mise run blood-update
   ```

4. **Push the fork branch** (history is rewritten by rebase, so use the lease):

   ```sh
   git -C ~/src/blood push --force-with-lease origin feature/horizon-arm64
   ```

   Never commit or rebase `dev`; leave it tracking `origin/dev`.

## Toolchain build recipe (manual, what `rebuild-toolchain.sh` runs)

Prerequisites: `/usr/bin/clang-19`, devkitPro at `/opt/devkitpro`, and an existing horizon-capable
compiler as bootstrap seed. Upstream release seeds (including `~/.blood/toolchains/v0.0.25/blood`)
reject `@target(os: "horizon")` in `std/`, so the seed defaults to the current pinned
`~/.blood/toolchains/v0.0.26-horizon/blood` (or set `BLOOD_SEED=/path/to/blood`).

```sh
set -eu
repo=/home/olly/src/blood
seed=$HOME/.blood/toolchains/v0.0.26-horizon/blood   # horizon-capable bootstrap seed
stage=$(mktemp -d "$HOME/.blood/toolchains/.stage-toolchain.XXXXXX")
mkdir -p "$stage/home" "$stage/tmp" "$stage/logs" "$stage/toolchain" "$stage/db"

# 1. Stage only the compiler bootstrap closure (std, compiler, pkg/binfmt, pkg/core, pkg/diff, pkg/verify).
sh "$repo/tools/stage-bootstrap-ws.sh" "$stage/src" "$repo"

# 2. Release-build blood.drive.main from the staged checkout with the seed.
run_env() {
  env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    HOME="$stage/home" TMPDIR="$stage/tmp" \
    BLOOD_CALLS=off BLOOD_STD_STORE=0 BLOOD_OBJ_CACHE=0 \
    BLOOD_CC=/usr/bin/clang-19 BLOOD_CPU=generic BLOOD_JOBS=4 "$@"
}
(cd "$stage/src" && run_env "$seed" --db "$stage/db" build blood.drive.main \
  -o "$stage/toolchain/blood")

# 3. Seal a fresh std-store with the new compiler (the K2 seal binds the exact binary bytes;
#    strip manually first if you strip at all — 0.0.28 release builds are stripped already).
(cd "$stage/src" && run_env "$stage/toolchain/blood" build --std-store "$stage/toolchain/std-store")
chmod 0755 "$stage/toolchain/blood"
find "$stage/toolchain/std-store" -type d -exec chmod 0755 {} +
find "$stage/toolchain/std-store" -type f -exec chmod 0444 {} +

# 4. Verify the staged toolchain before installing.
BLOOD_TOOLCHAIN_DIR="$stage/toolchain" sh ~/src/nsw/tools/horizon-gate.sh

# 5. Swap into the pin, keep the old dir as backup, re-verify, then delete the backup.
old=$HOME/.blood/toolchains/v0.0.26-horizon
mv "$old" "$old.bak.$$"
mv "$stage/toolchain" "$old"
BLOOD_TOOLCHAIN_DIR="$old" sh ~/src/nsw/tools/horizon-gate.sh
rm -rf "$old.bak.$$"
```

The installed layout is exactly:

```
~/.blood/toolchains/v0.0.26-horizon/
  blood               # stripped release x86-64 compiler, 0755
  std-store/          # sealed k2-std store (sysroot.k2 + k2-std/), dirs 0755, files 0444
```

Probe build command used by the gate (run from a copy of each `apps/*probe` package so the fork's
whole workspace manifest is not loaded):

```sh
BLOOD_STD_STORE=$HOME/.blood/toolchains/v0.0.26-horizon/std-store \
BLOOD_CC=/usr/bin/clang-19 BLOOD_CPU=generic DEVKITPRO=/opt/devkitpro \
  ~/.blood/toolchains/v0.0.26-horizon/blood build deviceprobe.main --release \
  --target horizon-arm64 -o /tmp/deviceprobe.nro
```

On-console iteration: open Sphaira → Netloader on the Switch and run
`/opt/devkitpro/tools/bin/nxlink -a <switch-ip> -s /tmp/deviceprobe.nro` from nexus.
