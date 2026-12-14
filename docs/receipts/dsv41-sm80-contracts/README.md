# DeepSeek V4.1 family contracts below sm_90: the arch-absent load and its sm_80 receipts

## What runs

`zig build fatbins-dsv41 dsv41-test -Ddsv41-nvcc=/path/to/nvcc -Ddsv41-sms=80 -Dstrip=true -Doptimize=ReleaseFast` builds
the family images for an SM list and installs `tf-dsv41-test`, the family's contract runner. Units whose minimum SM sits
above every requested target come out as inert empty images; the loader then skips exactly those modules and resolves the
rest, so a device below sm_90 runs every contract the hardware can serve instead of being refused at load.

The commands, in order, each under its own timeout:

    tf-dsv41-test symbols
    tf-dsv41-test kvsplit
    tf-dsv41-test exchanges
    tf-dsv41-test mhc-probe
    tf-dsv41-test x3gm3-bench
    tf-dsv41-test x3ld-epi

The attention, top-k and opt-in lin2 instances refuse on this build by design (DeepSeekRequiresSm90 at the launch, not at
load); `symbols` is the check that everything else resolves.

## Results

Card: a single CMP 170HX (sm_80, 74 SMs), 40960 MiB, 0 MiB used before and after the run, no new Xid events. Runner
`tf-dsv41-test` sha256 1d1a8265c3d0664398d9a4cc24994ea1d96226c5550e408f8bfedbc90f92eed1, built from this tree's
fatbins-dsv41 step with nvcc 13.3.

| Command | Result |
|---|---|
| symbols | PASS dsv41 symbols: every instance resolved (74 SMs) |
| kvsplit | PASS BITEXACT kvsplit dense + gather == kv/split.zig HostKernels (R 1 x K 512, 584 B rows, psh 7, world 2; R 16 x K 512, row mode; R 3 x K 1024, 136 B rows, psh 7, world 3) |
| exchanges | PASS BITEXACT exchanges embed: 15 ids, every share edge, over vocab 1280 at worlds 1-4 (4/3/3 at 3) == each row x4 |
| mhc-probe | overhead 4.1 us (p10 4.1, p90 5.1) |
| x3gm3-bench | 384 experts, top-6, D 5120, I 1152, widths 4/6/8/10, 9 reps (median); every variant BITEXACT against the reference (contracts.txt) |
| x3ld-epi | BITEXACT; unfused 0.160 ms (4 launches), fused 0.158 ms (2 launches): 2.0 us (-1.3%) |

`contracts.txt` holds the runner's full output for the session above.
