# Qwen4-35B-A3B on a DGX Spark, with vLLM

`vllm/qwen4-spark` starts Alibaba's Qwen4-35B-A3B (the official FP8 files,
`Qwen/Qwen4-35B-A3B-FP8`, Apache-2.0) in the vLLM project's own container
(`vllm/vllm-openai:qwen4`) on one NVIDIA DGX Spark, or a machine built on the
same board with 128 GB. It answers the OpenAI API on port 8000 under the model
name `qwen4`.

## Run it

```bash
git clone https://github.com/Catalyst-Partners-Bahamas/model-serving
bash model-serving/vllm/qwen4-spark
docker logs -f qwen4
```

It needs Docker with the NVIDIA runtime (a DGX Spark ships with both), about
80 GB of free disk, and outbound HTTPS to Docker Hub and Hugging Face. The
first start downloads the container (about 27 GB) and the model (about 40 GB).
It is ready when the log says `OpenAI server is ready to accept requests`.

Check it from another machine:

```bash
curl http://<machine>:8000/v1/models
```

To pick up a change to the script: `git -C model-serving pull`, then run it
again. It replaces the running container and keeps the downloads.

## What the settings are, and why

| Setting | Why |
|---|---|
| `--kv-cache-dtype fp8` | The `qwen4` image cannot use the NVFP4 cache on this chip; the recipe's note says to use `fp8` with it. |
| `--gpu-memory-utilization 0.62` | The machine shares memory between the processor and the graphics chip. A reported run at 0.75 froze the whole machine. Stay at or under 0.68. |
| `--max-model-len 262144`, `--max-num-seqs 8` | The values the model was reported running with at that memory setting. |
| `--enable-auto-tool-choice`, `--tool-call-parser qwen4`, `--reasoning-parser qwen4` | Tool calls, and thinking kept apart from the answer. |
| `--default-chat-template-kwargs '{"enable_thinking":false}'` | The model thinks before answering unless told not to, which is slow for classification and has an open bug with tool calls (vllm-project/vllm#72149). `THINKING=on` leaves this line out. |
| `--restart always` | Comes back after a reboot. |

## Not verified

- These settings come from the vLLM recipe and from one person's published
  run on a Spark. They were not run by us before this was written.
- Turning thinking off for every request with the chat-template setting is
  what the model's page describes, but no published run confirms it on this
  container. If the container will not start and the log names that option,
  run with `THINKING=on`.
- If Docker reports no matching manifest for the image, run with
  `IMAGE=vllm/vllm-openai:qwen4-arm64-cu132`.

## Before putting it on a network

The server has no password and no encryption. Anything that can reach port
8000 can use the model. Limit the port to the machines that need it, or put a
reverse proxy with TLS in front.

## Sources

- vLLM recipe: https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B?hardware=dgx_spark_gb10
- Model page: https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
- A published run on one Spark: https://github.com/tonyd2wild/Qwen4-35B-A3B-DGX-Spark
