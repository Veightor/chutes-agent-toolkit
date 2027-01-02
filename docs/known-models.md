# Known Chutes.ai Models (Auto-Refreshed Snapshot)

This file is generated from the public Chutes OpenAI-compatible model endpoint. Do not edit it by hand; run `python3 scripts/update_chutes_models.py` instead.

Source: `GET https://llm.chutes.ai/v1/models` (no auth headers sent)
Last updated: 2027-01-02 16:18 UTC

## Summary

- Models returned: **42**
- TEE/confidential-compute models: **27/42**
- Models advertising `tools`: **42**
- Models advertising `json_mode`: **42**
- Models advertising `structured_outputs`: **39**
- The models endpoint carries pricing and capability metadata, but not TTFT/TPS latency stats. For live latency/throughput data, use `GET https://api.chutes.ai/invocations/stats/llm` or the `default:latency` / `default:throughput` routing aliases.

## Live model table (USD per 1M tokens)

| Model ID | $ in | $ out | Cache read | Context | Quant | Engine | TEE | Modalities | Features |
|---|---:|---:|---:|---:|---|---|---|---|---|
| `moonshotai/Kimi-K3.1-Pro-TEE` | 2.7 | 13.5 | 0.27 | 1049k | mxfp4 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `moonshotai/Kimi-K3-TEE` | 2.3 | 12 | 0.17411 | 1049k | mxfp4 | sglang | yes | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.2-Fast` | 2.45 | 7.7 | 0.49 | 1049k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.1-TEE` | 1.95 | 6.2 | 0.312 | 203k | fp8 | sglang | yes | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-2.4T-A95B` | 2 | 6 | 0.25 | 1000k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-Max-0902` | 2 | 6 | 0.25 | 1000k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.3-Prime` | 1.867 | 5.867 | 0.374 | 1049k | — | chutes | no | text | json_mode, tools, reasoning |
| `Amazon-FMR/Ergo-TEE` | 1.6 | 5.05 | 0.0544 | 1049k | mxfp4 | vllm | yes | text | json_mode, tools, structured_outputs, reasoning |
| `deepseek-ai/DeepSeek-V3.2-TEE` | 1.42 | 4.7 | 0.2982 | 164k | fp8 | vllm | yes | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen4-Max` | 1.5 | 4.5 | 0.075 | 1000k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.4-TEE` | 1.4 | 4.4 | 0.25998 | 262k | fp4 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.2-TEE` | 1.35 | 4.25 | 0.135 | 1049k | fp4 | vllm | yes | text | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.4` | 1.307 | 4.107 | 0.261 | 1049k | — | chutes | no | text+image+video | json_mode, tools, reasoning |
| `zai-org/GLM-5.3` | 1.225 | 3.85 | 0.245 | 1049k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `moonshotai/Kimi-K2.7-Code` | 0.832 | 3.5 | 0.167 | 262k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash-1214-TEE` | 0.65 | 3.35 | 0.0065 | 1049k | fp8 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4-Pro` | 1.6 | 3.2 | 0.133 | 1000k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.6-27B-TEE` | 0.31 | 3.04 | 0.1178 | 262k | fp8 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `deepseek-ai/DeepSeek-V4-Pro-0813` | 0.85 | 2.65 | 0.12 | 1000k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `dealignai/GLM-5.3-Flash-UNCENSORED-TEE` | 0.7 | 2.4 | 0.161 | 1049k | fp8 | vllm | yes | text | json_mode, structured_outputs, tools, reasoning |
| `tencent/Hy4.1-Flash-TEE` | 0.6 | 2.4 | 0.06 | 1049k | int4 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `orcarouter/Qwen3.8-27B-Uncensored-TEE` | 0.1 | 2 | 0.05 | 262k | fp8 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `Qwen/Qwen3.5-27B-TEE` | 0.225 | 1.88 | 0.05625 | 262k | fp8 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-27B-TEE` | 0.075 | 1.56 | 0.0204 | 262k | fp8 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `dealignai/DeepSeek-V4.1-Flash-1214-UNCENSORED-TEE` | 0.55 | 1.4 | 0.077 | 1049k | fp8 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4-Flash-0731` | 0.411 | 1.232 | 0.041 | 1000k | — | chutes | no | text | json_mode, tools, reasoning |
| `coder3101/gemma-4-31B-it-heretic-TEE` | 0.4 | 1.2 | 0.2 | 131k | fp4 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `meta/Muse-Glimmer-1.5-30B-TEE` | 0.3 | 1.2 | 0.039 | 1049k | fp4 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash` | 0.2 | 0.8 | 0.005 | 1000k | — | chutes | no | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 0.2 | 0.8 | 0.005 | 1000k | — | chutes | no | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash-1214` | 0.2 | 0.8 | 0.005 | 1000k | — | chutes | no | text+image | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3-Coder-Next-TEE` | 0.11 | 0.8 | 0.0495 | 262k | fp4 | vllm | yes | text | json_mode, structured_outputs, tools |
| `Qwen/Qwen3-VL-30B-A3B-Instruct-TEE` | 0.17 | 0.65 | 0.085 | 262k | fp4 | vllm | yes | text+image | json_mode, structured_outputs, tools |
| `openai/gpt-oss-120b-TEE` | 0.12 | 0.5 | 0.042 | 131k | mxfp4 | vllm | yes | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-Flash` | 0.142 | 0.446 | 0.0152 | 1000k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen4-35B-A3B-TEE` | 0.06 | 0.37 | 0.003 | 1049k | fp4 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `Qwen/Qwen3-30B-A3B-Instruct-2507-TEE` | 0.1 | 0.32 | 0.05 | 262k | fp4 | vllm | yes | text | json_mode, structured_outputs, tools |
| `google/gemma-4-31B-turbo-TEE` | 0.095 | 0.29 | 0.05605 | 131k | fp4 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `thinkingmachines/Inkling-2-Mini-TEE` | 0.06 | 0.24 | 0.02838 | 262k | fp4 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `google/gemma-4-26B-A4B-it-TEE` | 0.04 | 0.146 | 0.0108 | 262k | fp4 | vllm | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `sn120/SN120-I-9B-TEE` | 0.0306 | 0.1223 | 0.00306 | 262k | bf16 | vllm | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `mistralai/Mistral-Nemo-Instruct-2407-TEE` | 0.03 | 0.03 | 0.015 | 131k | fp8 | vllm | yes | text | json_mode, structured_outputs, tools |

## Quick picks generated from the live snapshot

### Cheapest listed models

- `mistralai/Mistral-Nemo-Instruct-2407-TEE` ($0.03/$0.03, context 131k, text)
- `sn120/SN120-I-9B-TEE` ($0.0306/$0.1223, context 262k, text+image)
- `google/gemma-4-26B-A4B-it-TEE` ($0.04/$0.146, context 262k, text+image)

### Cheapest image-capable models

- `sn120/SN120-I-9B-TEE` ($0.0306/$0.1223, context 262k, text+image)
- `google/gemma-4-26B-A4B-it-TEE` ($0.04/$0.146, context 262k, text+image)
- `thinkingmachines/Inkling-2-Mini-TEE` ($0.06/$0.24, context 262k, text+image)

### Largest context windows

- `Amazon-FMR/Ergo-TEE` ($1.6/$5.05, context 1049k, text)
- `Qwen/Qwen4-35B-A3B-TEE` ($0.06/$0.37, context 1049k, text+image)
- `dealignai/DeepSeek-V4.1-Flash-1214-UNCENSORED-TEE` ($0.55/$1.4, context 1049k, text+image)

### Tool-capable examples

- `google/gemma-4-26B-A4B-it-TEE` ($0.04/$0.146, context 262k, text+image)
- `Qwen/Qwen3-30B-A3B-Instruct-2507-TEE` ($0.1/$0.32, context 262k, text)
- `mistralai/Mistral-Nemo-Instruct-2407-TEE` ($0.03/$0.03, context 131k, text)
- `deepseek-ai/DeepSeek-V3.2-TEE` ($1.42/$4.7, context 164k, text)
- `Qwen/Qwen3-VL-30B-A3B-Instruct-TEE` ($0.17/$0.65, context 262k, text+image)

## Routing aliases

Chutes supports routing aliases that can be used as model values:

- `default`
- `default:latency`
- `default:throughput`

Use concrete model IDs when you need a specific model, context window, capability set, or price. Use routing aliases when you want Chutes to choose from the live pool.

## Defensive usage notes

- Treat this file as a convenience snapshot; the source of truth is always the live `/v1/models` endpoint.
- Check `confidential_compute` for privacy-sensitive tasks; do not rely only on a `-TEE` suffix.
- Check `supported_features` before promising tools, JSON mode, structured outputs, or reasoning behavior.
- Check `supported_sampling_parameters` before sending advanced sampling controls.
- Prompt-cache pricing, when present, is in `pricing.input_cache_read`.
