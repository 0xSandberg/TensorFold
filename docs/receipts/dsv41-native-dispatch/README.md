# Native dispatch receipt: DeepSeek reaches the family's serve engine behind the refusal layer

## What runs

The native binary (this tree, default build with the family's own images installed) is pointed at a fake model dir
(a `config.json` with `model_type` `deepseek_v41` plus a tokenizer) and asked to serve it, twice, each under its own
timeout and an exclusive lock:

    tensorfold-native serve <dir>                              # run 1: no opt-in
    TF_EXPERIMENTAL=deepseek tensorfold-native serve <dir>     # run 2: opt-in, no family assets

Nothing loads on either path, by design: run 1 is refused by the backend refusal layer, naming the opt-in; run 2
passes the refusal layer (the dispatch arm), reaches the family's own serve engine and is refused at that engine's
asset gate. The dispatch is proven end to end without a model, and no device work happens.

## Results

Card: a single CMP 170HX (sm_80), 0 MiB used before and after the run, no new Xid events. Binary `tensorfold-native`
sha256 044fcd2506357ca6d7fafc70028368cbea84cf83b476b03c37ba5f9ae90b1e92; driver script sha256
59c729f7e29cc09096cdcdc272174feb83560d0435e98632b29209f20a6edbc3.

| Run | Result |
|---|---|
| serve, no opt-in | rc=1, refused by the backend refusal layer: `tensorfold: DeepSeek-V4.1 CUDA is experimental in 1.1.1 while whole-model gate #827 is pending; set TF_EXPERIMENTAL=deepseek to opt in` |
| serve, TF_EXPERIMENTAL=deepseek, no assets | rc=1, refused by the family's own asset gate: `tensorfold: TF_DSV41_ASSETS: the dir with rope.bin, engram-token-map.bin and aot/ (cuda_model.zig)` |

`contracts.txt` holds the run's output. Build side: the default native build (no dsv41 flags) is rc=0 with every
family fatbin byte-equal to the base build, and the host test suites (including this family's serve/cuda/line tests)
are rc=0.
