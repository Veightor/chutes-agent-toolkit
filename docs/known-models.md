# Known Chutes.ai Models (Auto-Refreshed Snapshot)

This file is generated from the public Chutes OpenAI-compatible model endpoint. Do not edit it by hand; run `python3 scripts/update_chutes_models.py` instead.

Source: `GET https://llm.chutes.ai/v1/models` (no auth headers sent)
Last updated: 2026-12-17 15:49 UTC

## Summary

- Models returned: **25**
- TEE/confidential-compute models: **17/25**
- Models advertising `tools`: **24**
- Models advertising `json_mode`: **24**
- Models advertising `structured_outputs`: **24**
- The models endpoint carries pricing and capability metadata, but not TTFT/TPS latency stats. For live latency/throughput data, use `GET https://api.chutes.ai/invocations/stats/llm` or the `default:latency` / `default:throughput` routing aliases.

## Live model table (USD per 1M tokens)

| Model ID | $ in | $ out | Cache read | Context | Quant | Engine | TEE | Modalities | Features |
|---|---:|---:|---:|---:|---|---|---|---|---|
| `moonshotai/Kimi-K3-TEE` | 1.85 | 9.5 | 0.140045 | 1049k | mxfp4 | sglang | yes | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.2-Fast` | 2.45 | 7.7 | 0.49 | 1049k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-2.4T-A95B` | 2 | 6 | 0.25 | 1000k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.8-Max-0902` | 2 | 6 | 0.25 | 1000k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen4-Max` | 1.5 | 4.5 | 0.075 | 1000k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.2-TEE` | 1.25 | 3.95 | 0.125 | 1049k | fp4 | sglang | yes | text | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.3` | 1.225 | 3.85 | 0.245 | 1049k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `moonshotai/Kimi-K2.7-Code` | 0.832 | 3.5 | 0.167 | 262k | — | chutes | no | text+image+video | json_mode, structured_outputs, tools, reasoning |
| `zai-org/GLM-5.1-TEE` | 0.94 | 2.95 | 0.17014 | 203k | fp8 | sglang | yes | text | json_mode, structured_outputs, tools, reasoning |
| `Amazon-FMR/Ergo-TEE` | 0.85 | 2.65 | 0.028475 | 1049k | mxfp4 | vllm | yes | text | json_mode, tools, structured_outputs, reasoning |
| `deepseek-ai/DeepSeek-V4-Pro-0813` | 0.85 | 2.65 | 0.15 | 1000k | — | chutes | no | text | json_mode, structured_outputs, tools, reasoning |
| `Qwen/Qwen3.6-27B-TEE` | 0.249 | 2.43 | 0.09462 | 262k | fp8 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `Qwen/Qwen3.5-27B-TEE` | 0.18 | 1.5 | 0.045 | 262k | fp8 | sglang | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `orcarouter/Qwen3.8-27B-Uncensored-TEE` | 0.06 | 1.5 | 0.03 | 262k | fp8 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-TEE` | 0.35 | 1.4 | 0.049 | 1049k | fp8 | sglang | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash-1214-TEE` | 0.35 | 1.4 | 0.049 | 1049k | fp8 | sglang | yes | text+image | json_mode, structured_outputs, tools, reasoning |
| `dealignai/DeepSeek-V4.1-Flash-1214-UNCENSORED-TEE` | 0.32 | 1.28 | 0.0448 | 1049k | — | vllm | yes | text | — |
| `Qwen/Qwen3.8-27B-TEE` | 0.06 | 1.25 | 0.01632 | 262k | fp8 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `coder3101/gemma-4-31B-it-heretic-TEE` | 0.4 | 1.2 | 0.2 | 131k | fp4 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 0.3 | 1.2 | 0.03 | 1000k | — | chutes | no | text+image | json_mode, structured_outputs, tools, reasoning |
| `dealignai/GLM-5.3-Flash-UNCENSORED-TEE` | 0.165 | 0.55 | 0.076065 | 1049k | fp8 | sglang | yes | text | json_mode, structured_outputs, tools, reasoning |
| `google/gemma-4-31B-turbo-TEE` | 0.12 | 0.37 | 0.0708 | 131k | fp4 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `Qwen/Qwen4-35B-A3B-TEE` | 0.029 | 0.175 | 0.00145 | 1049k | fp4 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `google/gemma-4-26B-A4B-it-TEE` | 0.032 | 0.117 | 0.00864 | 262k | fp4 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |
| `thinkingmachines/Inkling-2-Mini-TEE` | 0.0241 | 0.0965 | 0.0113993 | 262k | fp4 | sglang | yes | text+image | json_mode, tools, structured_outputs, reasoning |

## Quick picks generated from the live snapshot

### Cheapest listed models

- `thinkingmachines/Inkling-2-Mini-TEE` ($0.0241/$0.0965, context 262k, text+image)
- `Qwen/Qwen4-35B-A3B-TEE` ($0.029/$0.175, context 1049k, text+image)
- `google/gemma-4-26B-A4B-it-TEE` ($0.032/$0.117, context 262k, text+image)

### Cheapest image-capable models

- `thinkingmachines/Inkling-2-Mini-TEE` ($0.0241/$0.0965, context 262k, text+image)
- `Qwen/Qwen4-35B-A3B-TEE` ($0.029/$0.175, context 1049k, text+image)
- `google/gemma-4-26B-A4B-it-TEE` ($0.032/$0.117, context 262k, text+image)

### Largest context windows

- `Amazon-FMR/Ergo-TEE` ($0.85/$2.65, context 1049k, text)
- `Qwen/Qwen4-35B-A3B-TEE` ($0.029/$0.175, context 1049k, text+image)
- `dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-TEE` ($0.35/$1.4, context 1049k, text+image)

### Tool-capable examples

- `google/gemma-4-26B-A4B-it-TEE` ($0.032/$0.117, context 262k, text+image)
- `Qwen/Qwen3.8-27B-TEE` ($0.06/$1.25, context 262k, text+image)
- `google/gemma-4-31B-turbo-TEE` ($0.12/$0.37, context 131k, text+image)
- `Qwen/Qwen4-35B-A3B-TEE` ($0.029/$0.175, context 1049k, text+image)
- `dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-TEE` ($0.35/$1.4, context 1049k, text+image)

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
