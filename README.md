# Project Aztec

> Forked from [Project Maya](https://github.com/mw00/project-maya), created and led by **Peasant Smith** ([@mw00](https://github.com/mw00)) and co-maintained with [@needmorevram](https://github.com/needmorevram).

## Install

```sh
git clone https://github.com/thomas9120/project-aztec.git && cd project-aztec
./setup.sh
```

Run the two commands above and answer a few questions (Enter takes the recommended choice).
The setup shows every download before it starts it, builds everything once (20-40 minutes plus the download) and
**starts the model**. Then open `http://127.0.0.1:8080`. Ctrl+C stops it, and `./setup.sh` starts it again right away.

- **Windows:** `START-MAYA.bat` instead of `./setup.sh` - see [docs/WINDOWS.md](docs/WINDOWS.md).
- **AMD:** [docs/AMD_MAYA.md](docs/AMD_MAYA.md).
- **Mac with Apple Silicon (experimental, GLM-5.3-Flash only):** `./maya.sh --backend metal` (on a Mac, `./maya.sh`
  picks Metal by itself) - see [docs/METAL.md](docs/METAL.md). Built and unit-tested on GitHub's Macs, not yet tested
  by us with the real model (we have no Mac): if you run it, please tell us how it went in an issue.
- **Intel Arc (preview, Inkling 2 Mini only):** a discrete Arc card (A-series or B-series, 8 GB of VRAM or more) on Windows or on
  Linux through WSL2; `START-MAYA.bat` / `./setup.sh` picks it by itself on a PC without an NVIDIA or supported AMD card
  (`--backend intel`). It needs Intel's oneAPI DPC++/C++ compiler; oneMKL from the same installer gives full prompt-reading speed (optional) - see the
  v1.1.90 entry in [CHANGELOG.md](CHANGELOG.md). Integrated Intel graphics are not supported. Tested by us on one Arc B580.
  Other models on Intel: not yet; a community report of the Maya-XS DeepSeek GGUFs on llama.cpp's SYCL backend:
  [docs/INTEL_ARC.md](docs/INTEL_ARC.md).
- **Updating:** the page's **Settings › About and updates**, or `git pull` then `./setup.sh`. The model isn't downloaded again.
- **Model files downloaded another way** (a download manager, another PC, a Hugging Face cache): `./maya.sh --import-model FOLDER`
  finds Maya's files in FOLDER by size and checksum, whatever they are called, and moves them into place (`--copy` when
  FOLDER is on another drive; the originals stay). Files that do not match are left alone.
- **Every option** (GPUs, context, a model folder you already have, remote access, ...): [docs/SETUP.md](docs/SETUP.md).

> **The start takes a few minutes:** the engine pins most of the free RAM (all but about 6 GB) for its expert tier,
> so other programs get little RAM while Maya runs.

## Supported models

Every Maya quant is named after its model, then its tier - XS, S, M or L, by how many bits its experts keep. The setup
recommends one for your PC; to pick one yourself, give its setup id: `./setup.sh --model glm-maya-s24`.

| Model | Maya quant · setup id | Size | Made for |
| --- | --- | ---: | --- |
| **[GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)**<br><sub>zai-org · MIT · 321 B, 18 B active · up to 1M context</sub> | **Maya-S** (default) · `glm-maya-s` | 96.5 GB | PCs with a smaller memory pool (RAM and VRAM together) |
| | Maya-S24 · `glm-maya-s24` | 94.7 GB | cards of 24 GB or less: ~1.5 GB more of the card for experts, decode +14% |
| | Maya-XS · `glm-maya-xs` | 73.4 GB | PCs with 64 GB of RAM and a 24 GB card, at 128K context |
| | Maya-M · `glm-maya-m` | 116 GB | a bigger memory pool; aimed at tool calls and front-end code |
| | Maya-M-Derisked · `glm-maya-m-derisked` | 116 GB | Maya-M with a weight edit by [Blackfrost_AI](https://x.com/Blackfrost_AI) that reduces blanket refusals; experimental |
| | Maya-L · `glm-maya-l` | 156.3 GB | the biggest memory pools; the closest to the original |
| **[GLM-5.3](https://huggingface.co/zai-org/GLM-5.3)**<br><sub>zai-org · [its own license](https://huggingface.co/zai-org/GLM-5.3) · 744 B, 40 B active · up to 1M context · text only</sub> | **Maya-XS** · `glm-5.3-maya-xs` | 170.0 GB | the whole model in a 192 GB memory pool (VRAM and RAM together); NVIDIA from the V100 on and AMD ([details](docs/GLM53.md)) |
| | UD-IQ2_M (unsloth) · `GLM-5.3-UD-IQ2_M` | 238.6 GB | the biggest memory pools; closer to the original |
| **[DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)**<br><sub>DeepSeek · MIT · 748 B</sub> | **Maya-S** (default) · `deepseek-maya-s` | 340 GB | any amount of memory: what VRAM and RAM don't hold is read from the SSD |
| | Maya-XS (v2) · `deepseek-maya-xs` | 277 GB | the whole model in a 128 GB PC's memory (the Engram tables stay on the SSD); v2 is about 12% closer to the original and about 20% faster at writing than v1 - running the setup again offers the update |
| **[MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash)**<br><sub>MiniMax · [MiniMax Community License](LICENSE.minimax-m31) · 428 B, 23 B active · up to 1M context</sub> | Maya-XS · `minimax-maya-xs` | 93 GB | the whole model in a 128 GB PC's memory |
| | Maya-S · `minimax-maya-s` | 122 GB | closer to the original |
| **[Hy4-Flash](https://huggingface.co/tencent/Hy4-flash)**<br><sub>Tencent · [Tencent Hy License](LICENSE.hy4-flash) · 220 B · up to 1M context · reads pictures · NVIDIA, AMD on Linux</sub> | Maya-XS · `hy4-flash-maya-xs`<br>Maya-S · `hy4-flash-maya-s`<br>Maya-M · `hy4-flash-maya-m`<br>Maya-L · `hy4-flash-maya-l` | 44.8 GB<br>53.0 GB<br>68.4 GB<br>89.5 GB<br>each + one 63.4 GB n-gram table | PCs with about 56-64 GB (Maya-XS; cards from 8 GB), 68-80 GB (Maya-S), 80-96 GB (Maya-M) or 104-128 GB (Maya-L) of RAM + VRAM; Maya-S, Maya-M and Maya-L on cards from 12 GB; the n-gram table stays on the SSD |
| **[Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**<br><sub>Thinking Machines · Apache 2.0 · 26 B · up to 1M context · reads pictures · NVIDIA and AMD (Linux and Windows)</sub> | [Maya-L](https://huggingface.co/peasantsmith/Inkling-2-Mini-Maya-GGUF) GGUF · `inkling-2-mini` | 17.6 GB | cards from 8 GB: the experts that don't fit stay in RAM; the whole model in VRAM from 24 GB |
| **[Inkling 2 Small](https://huggingface.co/thinkingmachines/Inkling-2-Small)**<br><sub>Thinking Machines · Apache 2.0 · 594 B, ~17 B active · up to 1M context · reads pictures · NVIDIA, AMD on Linux</sub> | [IQ2_XXS-mix](https://huggingface.co/peasantsmith/Inkling-2-Small-GGUF) GGUF · `inkling-2-small` | 150 GB | PCs with about 150 GB of RAM + VRAM: one or more cards from 12 GB (up to 8 on Linux), the experts that don't fit stay in RAM; or a Ryzen AI Max with 192 GB; its own MTP drafter |
| | [IQ1_S-mix](https://huggingface.co/peasantsmith/Inkling-2-Small-GGUF) GGUF · `inkling-2-small-iq1_s-mix` | 129.7 GB | PCs with about 130 GB of RAM + VRAM (the setup picks it where the 150 GB file does not fit); the same drafter and pictures |
| **[Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air)**<br><sub>inclusionAI · MIT · 128 B · 512 experts a layer, 8 a token · up to 262,144 context · reads pictures · NVIDIA (Linux and Windows), AMD on Linux</sub> | [Maya-S](https://huggingface.co/peasantsmith/Ling-3.2-air-Maya-GGUF) · `ling-3.2-air-maya-s`<br>Maya-M · `ling-3.2-air-maya-m`<br>Maya-L · `ling-3.2-air-maya-l` | 36.9 GB<br>46.0 GB<br>59.2 GB | PCs whose VRAM + RAM hold the file (the setup picks the largest that fits; what VRAM doesn't hold is computed on the CPU); thinking on or off, tool calls, MTP drafting with the model's own block |

**Which model fits your PC?** See [docs/MEMORY.md](docs/MEMORY.md) for each model's recommended memory (VRAM + RAM together).

All of them run on NVIDIA from the V100 / RTX 20 on, and on AMD and Windows; Hy4-Flash runs on NVIDIA (Linux and Windows) and on AMD on Linux (Strix Halo / Gorgon Halo, Radeon cards) and reads pictures on every card that runs it (8 GB cards included). DeepSeek's sizes include its Engram tables. The setup also offers unsloth's GGUF and
turboderp's and LibertAIDAI's EXL3 quants of DeepSeek, orcarouter's abliterated DeepSeek, Mia-AiLab's EXL3 quant of MiniMax,
turboderp's EXL3 quants of GLM, Qwen-3.8-Flash-Next (CYBER-FROST) as its Q5_K_M GGUF and Qwen-3.8-Flash-Next
itself as unsloth's UD-IQ2_XS GGUF, both with pictures
([its settings](docs/SETTINGS.md#qwen-38-flash-next-cyber-frost)), and Tencent's own Q4_K_M of Hy4-flash (AngelSlim's GGUF)
with MTP drafting (run on NVIDIA RTX 30 / A100 and newer, Linux; with pictures: `./maya.sh --setup --model hy4-flash-q4_k_m`;
[its settings](docs/SETTINGS.md#hy4-flash)), and Inkling 2 Mini (26 B) on its own engine:
unsloth's UD-Q4_K_XL GGUF on NVIDIA V100 / RTX 20 and newer from 8 GB, Linux and Windows (the experts that don't fit
stay in RAM; one GPU or more, up to 8; up to 1M context), or AMD Radeon from 12 GB and Halo on Linux and Windows, with pictures
(`./maya.sh --setup --model inkling-2-mini`; [docs/INKLING2.md](docs/INKLING2.md)). Inkling 2 Small (594 B) runs on the same engine, from about 130 GB of VRAM and RAM together (its 129.7 GB IQ1_S-mix; about 150 GB for the IQ2_XXS-mix, the setup's pick where it fits): one or more NVIDIA GPUs from 12 GB with the experts that don't fit in RAM (Linux; one GPU on Windows), an AMD Radeon from 12 GB or a Ryzen AI Max with 192 GB on Linux (`./maya.sh --setup --model inkling-2-small`). Ling-3.2-air runs on NVIDIA from the V100 / RTX 20 on, on Linux and Windows, and on one AMD RDNA 3 / 3.5 / 4 GPU or Ryzen AI Max APU under Linux (`./maya.sh --setup --model ling-3.2-air-maya-s`; [docs/LING.md](docs/LING.md)). **Each model's files, drafters, pictures and options:
[docs/MODELS.md](docs/MODELS.md).**
