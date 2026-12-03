# dLLM-Sim pre-registered predictions: SHA-256 of the frozen prediction files

Each file was written and made read-only before the corresponding measurements were run (registration times below are from the experiment log). This public commit was made on 2026-11-26; predictions registered after that date are committed here before their runs, so the commit timestamp is the public registration time. Only hashes are published; the files are available for artifact evaluation.

| file | sha256 | study | registered (UTC, from the experiment log) |
|---|---|---|---|
| s6_v1.json | `45a4436ab90389bf76d01ceb91d4140f1a6f00d4997ba94dd4beb08f9513950b` | serving-knob selection | 2026-11-24 |
| m3_v1.json | `9d54f13e7506b8c0ee1d190d08584bba099b916ee99ec96d14c920fe159145b0` | expert-parallel layout (MoRI vs allgather-RS) | 2026-11-25 04:50 |
| pd_v1.json | `0d74fdeb7818cfcf8e56b711f1d73a906899a02f04c9a3b86ce931c5903e4669` | prefill/decode disaggregation (1P1D, 2P2D) | 2026-11-25 18:41 |
| lc_v1.json | `939b26a83f081400da804fdfa74a8a668b08d631bf0ed5e43950191e61b30c0f` | long static contexts 256K-1M | 2026-11-26 ~10:58 |
| lc_v2_posthoc.json | `78bb50a1419f7d1dc520bf9ec8891dfed59f6cafd5d029a46f1b2577a9898cad` | long-context post-hoc v2 (held-out sizes) | 2026-11-26 12:25 |
| lc_fwd_v1.json | `64fd6ca641af08db5583ab2f12f315c0cd19101e63202be8c0fb782404e94aae` | forward long-context scenarios never run (BF16 C=8@1M, C=6@768K, C=8@512K; FP8 192K-896K) | 2026-11-26 17:56 (public commit before runs) |
| s6_sdar_v1.json | `74f901de61c0765145886dc8f3ce47daa7f98569283e03e024dd4b3b61b08ed5` | serving-knob selection, SDAR-8B grid (replaces LLaDA2.2 grid) | 2026-11-26 18:44 (committed here before any run) |
| lcap_v1.json | `9965601dc04f390e8962c05f4b205ddebfc482224aad08228390642bd115d8ea` | long-context scheduling: KV-capacity boundary (1M C=10/12, 512K C=20/24), head-of-line blocking of short requests behind a 1M prefill, P/D at 128K/240K (C=1/4/8/16) | 2026-11-27 02:36 (public before runs) |
| scale_s1_v1.json | `a2677b57de10b5fe602234026dcadb0b645def66906f3925b5cf741f13d711e6` | scale S1: P/D ratio & scale (1P1D..3P1D, 4P4D/2P6D/6P2D) vs colocated replicas | 2026-11-27 03:00 |
| scale_s2_v1.json | `7baeeb661ceb9b13dc2aa6336512cb7fb2efeb9d56d6299696c6da3475f307c5` | scale S2: MoRI-EP scaling 2/4/8 nodes after the receive-row fix | 2026-11-27 03:00 |
| sdar_offgrid_v1.json | `915f264171aa4222169ad46dd0738c9b0cca74993c2f5ffe560df33e66f067ab` | SDAR-8B SGLang concurrency curves at off-grid knobs (t 0.75/0.85 x mrr 12/24) | 2026-11-30 06:48 |
| p18_heldout_v1.json | `d8cbd96ca90bb2a80b2b627137689dec03ea066caa95336810814ac2f2b85136` | knob selection on held-out prompt sets (MATH-500/MBPP/Dolly; k from disjoint sets), DiffusionGemma/vLLM + SDAR-8B/SGLang; scoring rule, tolerance, verdicts and all baselines (incl. equal-budget measuring) frozen | 2026-12-02 17:09 (public before runs) |
| p18_ep3_v1.json | `7cb396f287289a8bb4067bc17f1eed285ba1212bdfbeb8a5354b0b4c2d4483c8` | MoRI-EP at an unmeasured scale (3 nodes) incl. 3 never-measured concurrencies; frozen formula + anchored variant; baselines and verdict rule frozen | 2026-12-02 17:09 (public before runs) |
| p18_pdlong_v1.json | `a9b81c56c9f168edad2e2f66241a49c0c1d095a6d8af7a6bf161d1961b419383` | long-context P/D vs colocated at unmeasured contexts (64K, 192K; C 32/128, 2 nodes): forward test of the post-hoc contention term; baselines and verdict rule frozen | 2026-12-02 17:13 (public before runs) |

p18_ep3_v1.json WITHDRAWN 2026-12-02 17:13 before any run: 3-node DP24xEP24 is not a valid MoRI configuration for this model (128 experts do not split evenly over 24 expert-parallel ranks). Replaced by p18_pdlong_v1.json.
| p19_char_v1.json | `0f7b402e99a1f83244683071cf48a7af020aa8f7707c5d908383b1b5af97e0bb` | PLAN §19 Phase 1 small-context characterization: DiffusionGemma (vLLM) + SDAR-8B (SGLang), 12 held-out cells each (P 1K-32K x C 1-256); calibrated on 4 anchor cells; throughput, p50 and stage-share predictions; equal-budget bilinear measuring baseline + unmodified dLLM-Sim; scoring rule and verdicts frozen | 2026-12-02 20:16 (public before runs) |
| p19_sdarfix_v1.json | `e5a229ce73f55ade7872bb9533980efc7e35b99483b776215e6ac0df49748201` | PLAN §19 SDAR latency fixes (p50 band u=0.12; two-cell probe) on FRESH prompt sets ARC-Challenge/BigCodeBench/Alpaca; SDAR-8B 6 rounds + DiffusionGemma 4 rounds (no-harm) | 2026-12-02 20:29 (public before runs) |
| p19_long_v1.json | `52fc565ed2ee3922edd722f094732d5814943228685279bc69a121585d7af6df` | PLAN §19 Phase 2b: DiffusionGemma 512K/1M (beyond native; timing only) wide-EP n=2/4 + P/D 1P1D/1P2D/2P2D vs colocated | 2026-12-02 20:29 (public before runs) |
| p19_mn_v1.json | `c9955dcc8164405f96a470c278f4679d4a89417b92423e88a9ad480131790b7d` | PLAN §19 Phase 2: DiffusionGemma MoRI-EP 8-node throughput (v2 fit on n=1,2,4) + multi-node per-stage split (C 64/256, n 2/4/8) | 2026-12-02 20:29 (public before runs) |
| p20_wideep_v1.json | `139d48538b6de3f2d17a18c41aa02f17ffbbd835cd3715ac9a4d287dd6b05567` | p20_wideep_v1: wide-EP 512K lockstep-prefill forward test (8-node 1 and 2 per rank, 4-node and 2-node 3 per rank), cold prompts | 2026-12-03 02:58 (public before runs) |
| p20_char_cold_v1.json | `721abd2b2dad4f02598b3411fbff83ce302c317238e5d7b62d9f1fbafa83da45` | p20_char_cold_v1: single-node held-out cells re-measured cold (no prompt reuse) + controlled prompt-reuse arm; calibration on cold anchors only | 2026-12-03 03:19 (public before runs) |
