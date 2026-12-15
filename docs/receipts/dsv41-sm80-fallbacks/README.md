# The sm_80 fallback contracts: deq2 and the single-CTA top-k on a CMP 170HX

## What runs

`zig build fatbins-dsv41 dsv41-test -Ddsv41-nvcc=/path/to/nvcc -Ddsv41-sms=80 -Dstrip=true -Doptimize=ReleaseFast`
builds the family images for sm_80 and installs `tf-dsv41-test`. On this build the split-variant attention is
compiled out (its kernels and instantiations sit behind an arch gate) and the cluster-dependent top-k/lin2 images
come out inert; the software deq2 twin and the single-CTA top-k fallback are what the runner exercises. Four
commands, in order, each under its own timeout:

    tf-dsv41-test symbols
    tf-dsv41-test deq2-sweep
    tf-dsv41-test topk-sm80
    tf-dsv41-test attn-heads

- `deq2-sweep` runs every e4m3 code (256 codes, low byte code / high byte 255-code, so both byte lanes see every
  value) at 13 UE8M0 exponent fields through the software deq2, and bit-compares the bf16x2 against the spec mirror.
  The mirror models the shared bf16 tail exactly: `__float2bfloat16_rn` canonicalizes NaN to 0x7fff regardless of
  the fp16 NaN's sign, identically on the sm_89+ hardware path, so every word is bit-comparable.
- `topk-sm80` checks the single-CTA fallback's picks against a reference selection on all three modes with
  adversarial ties, then times the decode shape.
- `attn-heads` bit-compares the 48 non-split attention forms against a 32-head launch's first 24 heads (a control
  variant must fail), skips the 192 split-variant forms on sm_80 by design, and times the decode shape.

## Results

Card: a single CMP 170HX (sm_80, 74 SMs), 0 MiB used before and after the run, no new Xid events. Runner
`tf-dsv41-test` sha256 12681a7da61bed2a07fbb121fdd8a7ea8d6045ddb6f0bd8a938324d99a9f5b88, built from this tree with
nvcc 13.3; driver script sha256 491d03a06c7a7bb1fef91e5a9f7cf3b8d331c31d56201af720a7bd13395c7391.

| Command | Result |
|---|---|
| symbols | PASS dsv41 symbols: every instance resolved (74 SMs) |
| deq2-sweep | PASS (256 codes x 13 scales; e4m3 NaN lands as 7fff/7fff bf16) |
| topk-sm80 | PASS — select/blocks/candidates with adversarial ties; perf: topk decode NK 8192 median 55.3 us (R 1) / 56.3 us (R 8), CL 2 ept 9 |
| attn-heads | PASS — 192 split forms skipped on sm_80; perf: attn decode ring 256 median 112.6 us (R 1) / 113.7 us (R 8); PASS BITEXACT 48 forms of 24 heads == a 32-head launch's first 24 (control caught), output sha256 d3b7659db7928dbb69a724697a420c47c1b260007ee5bfe6e5a31ab3c6cc20f9 |

`contracts.txt` holds the runner's full output.
