# model-serving

Scripts and runbooks for serving language models on machines we or our
clients run: one folder per serving approach, one script and one page per
model and machine. Each script is meant to be fetched and run on the machine
itself with as little typing as possible:

```bash
git clone https://github.com/Catalyst-Partners-Bahamas/model-serving
bash model-serving/<approach>/<script>
```

| Approach | Script | Model | Machine | Page |
|---|---|---|---|---|
| vLLM | `vllm/qwen4-spark` | Qwen4-35B-A3B (FP8) | NVIDIA DGX Spark, 128 GB | [vllm/qwen4-spark.md](vllm/qwen4-spark.md) |

Fixes for the machines themselves:

| Script | When | Page |
|---|---|---|
| `nvidia/report` | Before anything else: one screen of the machine's kernels and driver state, to paste to whoever is helping. Read-only | |
| `nvidia/driver` | `nvidia-smi` fails because the driver was installed for another kernel | [nvidia/driver.md](nvidia/driver.md) |
| `nvidia/kernel` | The driver cannot be installed for the running kernel: start once on the kernel that has it, with a way back | [nvidia/kernel.md](nvidia/kernel.md) |

## Rules for what goes here

- This repository is public. Nothing about a client, no addresses, no keys.
- A script reads anything secret (a Hugging Face token, an API key) from the
  environment and never contains one.
- Each page says where its settings come from and what was not verified.
- Script names are short, because some of them get typed by hand.
