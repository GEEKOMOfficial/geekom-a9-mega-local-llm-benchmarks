# Qwen3.8-Flash-Next with Strata on the A9 Mega 395

The **GEEKOM A9 Mega 395 with 128 GB of unified memory** runs Qwen3.8-Flash-Next with Strata in both memory-resident and SSD-backed modes. In these Strata measurements, **GSQ-RCO-IQ3_S (83.6 GB) reaches 47.9 tokens/s**, while **UD-Q4_K_XL (111.4 GB) reaches 42.4 tokens/s**, both at 4K input with multi-token prediction (MTP N=4).

The advantage continues at long context. At **128K input tokens**, the memory-resident configurations generate **37.2 tokens/s for IQ3_S** and **33.2 tokens/s for Q4_K_XL**. Q4_K_XL returns the first token in **111.58 seconds**, compared with **720.61 seconds** in the earlier single-device `llama.cpp` record: an **85% reduction in TTFT**, alongside **2.15× decode throughput**.

## Test setup and coverage

| Item | Recorded configuration |
| --- | --- |
| Device | One GEEKOM A9 Mega 395, AMD Ryzen AI MAX+ 395, Radeon 8060S, 128 GB memory |
| Device environment | Ubuntu 26.04 and ROCm 10.0.0 in the [395 hardware archive](../README.md#1-device-and-hardware-configuration) |
| Strata build | Launch paths identify `Strata-0.2.2-100400` and the `build-halo-100400/strata` executable; no commit hash is recorded |
| Models | `Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S.gguf` (83.6 GB) and `Qwen3.8-Flash-Next-UD-Q4_K_XL.gguf` (111.4 GB) |
| Residency | Memory-resident experts (`--resident-experts`) or SSD-backed experts (`--mmap-experts`) |
| Acceleration | MTP N=4, plus a baseline labeled MTP off / suffix drafting off |
| Context and KV cache | `--max-context 256000`, `--kv int8`; measured inputs from 128 to 128K tokens |
| Coverage | 56 measurements: two models × two residency modes × two acceleration settings × seven input lengths |

The Strata commands source `strata-rocm100400/scripts/env-100400.sh` and load the corresponding ROCm SDK libraries. The device environment above comes from the existing hardware archive.

Decode measures generation speed, prefill measures prompt processing speed, and time to first token (TTFT) measures the wait before the response starts. In the tables below, **baseline** means the MTP-off / suffix-off configuration. Prefill and TTFT columns report the MTP N=4 runs.

## Memory-resident performance

### GSQ-RCO-IQ3_S, 83.6 GB

| Input tokens | Decode, MTP N=4 (tok/s) | Decode, baseline (tok/s) | Prefill, MTP N=4 (tok/s) | TTFT, MTP N=4 (s) |
| --- | ---: | ---: | ---: | ---: |
| 128 | 42.9 | 32.4 | 258 | 0.52 |
| 4K | 47.9 | 31.7 | 971 | 4.24 |
| 8K | 42.0 | 32.0 | 1112 | 7.39 |
| 16K | 39.1 | 31.9 | 1185 | 13.85 |
| 32K | 40.0 | 31.6 | 1231 | 26.64 |
| 64K | 36.8 | 31.2 | 1214 | 54.01 |
| 128K | 37.2 | 25.9 | 1116 | 117.47 |

MTP increases recorded decode throughput by **18%–51%** across these input lengths. At 128K, decode rises from **25.9 to 37.2 tokens/s**, a **44% gain**. Prefill stays above 1100 tokens/s from 8K through 128K input.

### UD-Q4_K_XL, 111.4 GB

| Input tokens | Decode, MTP N=4 (tok/s) | Decode, baseline (tok/s) | Prefill, MTP N=4 (tok/s) | TTFT, MTP N=4 (s) |
| --- | ---: | ---: | ---: | ---: |
| 128 | 37.7 | 28.1 | 294 | 0.46 |
| 4K | 42.4 | 28.0 | 963 | 4.28 |
| 8K | 38.3 | 28.2 | 1043 | 7.88 |
| 16K | 35.8 | 27.2 | 1146 | 14.32 |
| 32K | 35.1 | 27.9 | 1212 | 27.06 |
| 64K | 31.9 | 27.5 | 1219 | 53.79 |
| 128K | 33.2 | 25.4 | 1175 | 111.58 |

MTP increases recorded decode throughput by **16%–51%**. At 128K, Q4_K_XL generates **31% faster** than its Strata baseline. Its MTP run also records a lower TTFT at that input length (**111.58 s vs 151.57 s**), although prefill and TTFT are close between the two settings at shorter inputs.

## SSD-backed performance

SSD-backed experts reduce the recorded memory readings while retaining **31.0 tokens/s for IQ3_S** and **29.1 tokens/s for Q4_K_XL** at 128K input with MTP N=4.

### GSQ-RCO-IQ3_S, 83.6 GB

| Input tokens | Decode, MTP N=4 (tok/s) | Decode, baseline (tok/s) | Prefill, MTP N=4 (tok/s) | TTFT, MTP N=4 (s) |
| --- | ---: | ---: | ---: | ---: |
| 128 | 33.5 | 28.3 | 24 | 7.90 |
| 4K | 44.8 | 27.9 | 620 | 6.52 |
| 8K | 36.6 | 28.1 | 860 | 9.62 |
| 16K | 36.1 | 27.8 | 992 | 16.62 |
| 32K | 34.2 | 27.2 | 1073 | 30.64 |
| 64K | 35.5 | 27.4 | 1093 | 60.06 |
| 128K | 31.0 | 26.5 | 1050 | 124.93 |

### UD-Q4_K_XL, 111.4 GB

| Input tokens | Decode, MTP N=4 (tok/s) | Decode, baseline (tok/s) | Prefill, MTP N=4 (tok/s) | TTFT, MTP N=4 (s) |
| --- | ---: | ---: | ---: | ---: |
| 128 | 30.4 | 24.1 | 33 | 5.76 |
| 4K | 34.8 | 23.8 | 505 | 8.00 |
| 8K | 30.7 | 24.0 | 709 | 11.67 |
| 16K | 31.1 | 24.0 | 810 | 20.35 |
| 32K | 30.4 | 23.8 | 890 | 36.93 |
| 64K | 28.9 | 23.3 | 870 | 75.45 |
| 128K | 29.1 | 23.3 | 862 | 152.18 |

At 128K, memory residency is **20% faster for IQ3_S decode** and **14% faster for Q4_K_XL decode** than the corresponding SSD-backed MTP run. The SSD-backed IQ3_S 128-token run records **7.90 seconds TTFT**, longer than its 4K run. The cause and cache state were not recorded, so this value is retained as measured.

### Memory readings at 128K input

Memory usage is reported as two-part readings. The accounting of the parenthesized component was not recorded, so these values should not be treated as total physical memory requirements or combined with SSD model sizes.

| Configuration | MTP N=4 reading (GB) | Baseline reading (GB) |
| --- | ---: | ---: |
| IQ3_S, memory-resident | 61.93 (+9.65) | 60.49 (+9.41) |
| Q4_K_XL, memory-resident | 91.26 (+10.14) | 89.91 (+10.23) |
| IQ3_S, SSD-backed | 22.67 (+6.48) | 21.05 (+6.59) |
| Q4_K_XL, SSD-backed | 30.50 (+7.60) | 29.05 (+7.67) |

## Comparison with the earlier 395 llama.cpp record

This comparison uses **memory-resident Q4_K_XL with Strata MTP N=4** and the earlier **single-device Q4_K_XL with `llama.cpp` MTP N=2**, both on the 128 GB 395. The earlier engine build is `b10909-mix-bea84f7`. [Earlier measurements and launch command](./qwen3.8-flash-next-llama-cpp.md#single-device)

| Input tokens | Strata decode (tok/s) | llama.cpp decode (tok/s) | Strata TTFT (s) | llama.cpp TTFT (s) |
| --- | ---: | ---: | ---: | ---: |
| 128 | 37.7 | 32.43 | 0.46 | 0.97 |
| 8K | 38.3 | 28.48 | 7.88 | 26.96 |
| 16K | 35.8 | 25.88 | 14.32 | 58.33 |
| 32K | 35.1 | 23.58 | 27.06 | 112.14 |
| 64K | 31.9 | 18.06 | 53.79 | 283.41 |
| 128K | 33.2 | 15.45 | 111.58 | 720.61 |

Strata records higher decode throughput and lower TTFT at every shared input length. At 128K, prefill rises from **181.89 to 1175 tokens/s (6.46×)**, and the first-token wait falls from about **12 minutes to 1 minute 52 seconds**. Decode throughput rises from **15.45 to 33.2 tokens/s (2.15×)**.

These figures compare the complete recorded configurations. The engine, MTP implementation and depth, memory handling, and runtime settings differ. They do not isolate an engine-only speedup. The earlier archive has no 4K single-device result.

## Runtime settings and data limits

The following key settings distinguish the tested configurations. The complete recorded commands are included in [Full measurements and launch commands](#full-measurements-and-launch-commands).

| Setting | Memory-resident | SSD-backed |
| --- | --- | --- |
| Expert residency | `--resident-experts` | `--mmap-experts` |
| Expert cache | `--expert-cache auto` | `--expert-cache 4096` |
| Prefill | `--prefill auto` | `--prefill auto` |
| Context and KV cache | `--max-context 256000 --kv int8` | `--max-context 256000 --kv int8` |
| VRAM reserve | `--vram-reserve-mib 700` | `--vram-reserve-mib 700` |

MTP runs specify `--mtp` and `--spec 4`; the baseline commands omit `--mtp` and set `--suffix-draft 0`. The resident MTP commands also set `--mtp-q4 all` and `--mtp-window 8192`. Settings beyond these options vary between runs.

Each configuration has one recorded measurement per input length. Generated output lengths differ between tests, so end-to-end totals should not be used as direct speedup ratios. Test dates, repeated-run variability, output-quality evaluations, and SSD model specifications were not recorded. The configured context limit is 256000, but no 256K Strata measurement is recorded for the 395.

## Full measurements and launch commands

Each section contains seven measurements and the original recorded launch command. Paths and dependencies must be adapted to the reproduction environment.

### IQ3_S, memory-resident, MTP N=4

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 414 | 0.52 | 258 | 42.9 | 10.15 | 61.96 (+8.86) |
| 4K | 597 | 4.24 | 971 | 47.9 | 16.68 | 61.90 (+9.12) |
| 8K | 898 | 7.39 | 1112 | 42 | 28.75 | 61.92 (+9.27) |
| 16K | 661 | 13.85 | 1185 | 39.1 | 30.73 | 61.92 (+9.33) |
| 32K | 670 | 26.64 | 1231 | 40 | 43.37 | 61.93 (+9.42) |
| 64K | 617 | 54.01 | 1214 | 36.8 | 70.75 | 61.99 (+9.59) |
| 128K | 686 | 117.47 | 1116 | 37.2 | 135.89 | 61.93 (+9.65) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/iq3_s","--native","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf","--ple-gguf","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00002-of-00002.gguf","--resident-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","auto","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--mtp","/home/user/.local/share/strata/Strata-data/mtp/rt-official","--mtp-q4","all","--mtp-window","8192","--max-context","256000","--kv","int8","--ple-io","direct","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/iq3_s/tokenizer","model_name":"qwen3.8-iq3-resident-official-mtp","log":"strata-iq3-resident-official-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"sampling":{"temperature":1.0,"top_p":0.95,"top_k":20},"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_F16":"1","STRATA_REFILL_PARTS":"1","STRATA_SPEC_COUPLED":"1","STRATA_SPEC_GUMBEL":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### IQ3_S, memory-resident, MTP and suffix off

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 294 | 0.53 | 255 | 32.4 | 9.58 | 60.48 (+9.27) |
| 4K | 814 | 4.22 | 977 | 31.7 | 29.87 | 60.49 (+9.06) |
| 8K | 680 | 7.35 | 1120 | 32 | 28.56 | 60.51 (+9.17) |
| 16K | 1021 | 13.61 | 1207 | 31.9 | 45.58 | 60.52 (+9.04) |
| 32K | 913 | 26.65 | 1231 | 31.6 | 55.51 | 60.49 (+9.08) |
| 64K | 841 | 53.79 | 1219 | 31.2 | 80.72 | 60.49 (+9.42) |
| 128K | 1243 | 113.13 | 1159 | 25.9 | 161.08 | 60.49 (+9.41) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/iq3_s","--native","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf","--ple-gguf","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00002-of-00002.gguf","--resident-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","auto","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--max-context","256000","--kv","int8","--ple-io","direct","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/iq3_s/tokenizer","model_name":"qwen3.8-iq3-resident-no-mtp","log":"strata-iq3-resident-no-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"sampling":{"temperature":1.0,"top_p":0.95,"top_k":20},"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_F16":"1","STRATA_REFILL_PARTS":"1","STRATA_SPEC_COUPLED":"1","STRATA_SPEC_GUMBEL":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### Q4_K_XL, memory-resident, MTP N=4

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 341 | 0.46 | 294 | 37.7 | 9.48 | 91.31 (+10.53) |
| 4K | 438 | 4.28 | 963 | 42.4 | 14.58 | 91.28 (+10.71) |
| 8K | 881 | 7.88 | 1043 | 38.3 | 30.86 | 91.26 (+10.96) |
| 16K | 735 | 14.32 | 1146 | 35.8 | 34.83 | 91.25 (+9.20) |
| 32K | 529 | 27.06 | 1212 | 35.1 | 42.11 | 91.25 (+10.68) |
| 64K | 419 | 53.79 | 1219 | 31.9 | 66.9 | 91.29 (+9.76) |
| 128K | 460 | 111.58 | 1175 | 33.2 | 125.41 | 91.26 (+10.14) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl","--native","/home/user/mode/Qwen3.8-Flash-Next-UD-Q4_K_XL/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf","--resident-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","auto","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--mtp","/home/user/.local/share/strata/Strata-data/mtp/rt-official","--mtp-q4","all","--mtp-window","8192","--max-context","256000","--kv","int8","--ple-io","direct","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl/tokenizer","model_name":"qwen3.8-q4-resident-official-mtp","log":"strata-q4-resident-official-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"sampling":{"temperature":1.0,"top_p":0.95,"top_k":20},"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_FUSED_KQ":"1","STRATA_PF_F16":"1","STRATA_REFILL_PARTS":"1","STRATA_SPEC_COUPLED":"1","STRATA_SPEC_GUMBEL":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### Q4_K_XL, memory-resident, MTP and suffix off

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 565 | 0.46 | 299 | 28.1 | 20.53 | 89.87 (+10.32) |
| 4K | 856 | 4.25 | 972 | 28 | 34.79 | 89.83 (+10.80) |
| 8K | 649 | 7.71 | 1067 | 28.2 | 30.69 | 89.81 (+11.17) |
| 16K | 760 | 13.75 | 1195 | 27.2 | 41.65 | 89.83 (+9.70) |
| 32K | 683 | 26.21 | 1252 | 27.9 | 50.65 | 89.83 (+9.70) |
| 64K | 426 | 52.85 | 1241 | 27.5 | 68.3 | 89.87 (+10.32) |
| 128K | 573 | 151.57 | 865 | 25.4 | 174.09 | 89.91 (+10.23) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl","--native","/home/user/mode/Qwen3.8-Flash-Next-UD-Q4_K_XL/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf","--resident-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","auto","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--max-context","256000","--kv","int8","--ple-io","direct","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl/tokenizer","model_name":"qwen3.8-q4-resident-no-mtp","log":"strata-q4-resident-no-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"sampling":{"temperature":1.0,"top_p":0.95,"top_k":20},"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_FUSED_KQ":"1","STRATA_PF_F16":"1","STRATA_REFILL_PARTS":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### IQ3_S, SSD-backed, MTP N=4

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 271 | 7.9 | 24 | 33.5 | 15.96 | 22.65 (+5.48) |
| 4K | 770 | 6.52 | 620 | 44.8 | 23.68 | 22.83 (+5.51) |
| 8K | 1497 | 9.62 | 860 | 36.6 | 50.49 | 22.83 (+5.58) |
| 16K | 647 | 16.62 | 992 | 36.1 | 34.51 | 22.66 (+5.89) |
| 32K | 636 | 30.64 | 1073 | 34.2 | 49.2 | 22.83 (+5.89) |
| 64K | 1083 | 60.06 | 1093 | 35.5 | 90.53 | 22.67 (+6.30) |
| 128K | 883 | 124.93 | 1050 | 31 | 153.38 | 22.67 (+6.48) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/iq3_s","--native","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf","--ple-gguf","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00002-of-00002.gguf","--mmap-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","4096","--prefill","auto","--spec","4","--spec-min-p","0.5","--mtp","/home/user/.local/share/strata/Strata-data/mtp/rt-official","--max-context","256000","--kv","int8","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/iq3_s/tokenizer","model_name":"qwen3.8-flash-next-iq3-s-official-mtp","log":"strata-iq3-s-official-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_F16":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### IQ3_S, SSD-backed, MTP and suffix off

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 501 | 2.88 | 45 | 28.3 | 20.55 | 21.03 (+5.79) |
| 4K | 531 | 7.26 | 567 | 27.9 | 26.26 | 21.16 (+5.69) |
| 8K | 625 | 10.8 | 761 | 28.1 | 33.01 | 21.05 (+5.85) |
| 16K | 1454 | 18.44 | 890 | 27.8 | 70.71 | 21.03 (+6.05) |
| 32K | 599 | 36.77 | 892 | 27.2 | 58.76 | 21.08 (+6.12) |
| 64K | 587 | 70.43 | 931 | 27.4 | 91.82 | 21.04 (+6.91) |
| 128K | 456 | 143.6 | 913 | 26.5 | 160.77 | 21.05 (+6.59) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/iq3_s","--native","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf","--ple-gguf","/home/user/mode/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00002-of-00002.gguf","--mmap-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","4096","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--max-context","256000","--kv","int8","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/iq3_s/tokenizer","model_name":"qwen3.8-flash-next-iq3-s-fast-no-mtp","log":"strata-iq3-s-fast-no-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_F16":"1","STRATA_SPEC_DEPTH":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### Q4_K_XL, SSD-backed, MTP N=4

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 332 | 5.76 | 33 | 30.4 | 16.65 | 30.49 (+6.75) |
| 4K | 574 | 8 | 505 | 34.8 | 24.47 | 30.51 (+6.86) |
| 8K | 602 | 11.67 | 709 | 30.7 | 31.24 | 30.66 (+6.76) |
| 16K | 564 | 20.35 | 810 | 31.1 | 38.45 | 30.50 (+6.98) |
| 32K | 528 | 36.93 | 890 | 30.4 | 54.27 | 30.68 (+6.96) |
| 64K | 925 | 75.45 | 870 | 28.9 | 107.42 | 30.51 (+7.30) |
| 128K | 815 | 152.18 | 862 | 29.1 | 180.15 | 30.50 (+7.60) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl","--native","/home/user/mode/Qwen3.8-Flash-Next-UD-Q4_K_XL/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf","--mmap-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","4096","--prefill","auto","--spec","4","--spec-min-p","0.5","--mtp","/home/user/.local/share/strata/Strata-data/mtp/rt-official","--max-context","256000","--kv","int8","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl/tokenizer","model_name":"qwen3.8-flash-next-q4-official-mtp","log":"strata-q4-official-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_FUSED_KQ":"1","STRATA_PF_F16":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

### Q4_K_XL, SSD-backed, MTP and suffix off

<details>
<summary>Seven measurements and launch command</summary>

| Input length | Output length | TTFT (s) | Prefill (tokens/s) | Decode (tokens/s) | End-to-end (s) | VRAM / memory (GB) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 128 | 373 | 4.17 | 31 | 24.1 | 19.61 | 29.04 (+6.97) |
| 4K | 886 | 8.47 | 486 | 23.8 | 45.65 | 29.19 (+6.96) |
| 8K | 566 | 12.78 | 643 | 24 | 36.32 | 29.05 (+7.19) |
| 16K | 1086 | 21.4 | 767 | 24 | 66.61 | 29.05 (+7.30) |
| 32K | 504 | 39.62 | 828 | 23.8 | 60.75 | 29.04 (+7.54) |
| 64K | 732 | 78.72 | 833 | 23.3 | 110.09 | 29.05 (+7.66) |
| 128K | 546 | 156.83 | 836 | 23.3 | 180.22 | 29.05 (+7.67) |

```bash
cd /home/user/Strata-0.2.2-100400 && source /home/user/strata-rocm100400/scripts/env-100400.sh && printf '%s\n' '{"exe":"/home/user/Strata-0.2.2-100400/build-halo-100400/strata","args":["--pack","/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl","--native","/home/user/mode/Qwen3.8-Flash-Next-UD-Q4_K_XL/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf","--mmap-experts","--expert-profile","/home/user/Strata-0.2.2-100400/data/expert-profile.bin","--expert-cache","4096","--prefill","auto","--spec","4","--spec-min-p","0.5","--suffix-draft","0","--max-context","256000","--kv","int8","--vram-reserve-mib","700"],"cwd":"/home/user/Strata-0.2.2-100400","tokenizer":"/home/user/.local/share/strata/Strata-data/packs/unsloth-ud-q4_k_xl/tokenizer","model_name":"qwen3.8-flash-next-q4-fast-no-mtp","log":"strata-q4-fast-no-mtp.log","host":"127.0.0.1","lib_dirs":["/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_devel/lib","/home/user/strata-rocm100400/lib/python3.12/site-packages/_rocm_sdk_libraries_gfx1151/lib"],"env":{"STRATA_HIPBLASLT_TUNING":"/home/user/Strata-0.2.2-100400/tools/hip/gfx1151-hipblaslt-100400.txt","STRATA_IGPU_PROMPT_SET":"1","STRATA_PF_FUSED":"1","STRATA_HC_Q8":"1","STRATA_PF_SWITCH_MIN_T":"4096","STRATA_PREFILL_STREAM_MIN":"128","STRATA_PF_FUSED_KQ":"1","STRATA_PF_F16":"1"}}' | /home/user/strata-rocm100400/bin/python -m serve.server --engine strata --port 8082 --config /dev/stdin
```

</details>

## Related records

- [395 hardware and earlier llama.cpp archive](../README.md)
- [Earlier 395 llama.cpp CSV](../test-records.csv)
- [388 Strata performance summary](../../A9-Mega-388/benchmarks/qwen3.8-flash-next-strata.md)
