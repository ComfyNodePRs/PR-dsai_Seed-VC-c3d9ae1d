[中文](README-CN.md) | [English](README.md)

# dsai_Seed-VC — Seed-VC voice conversion for ComfyUI (dsai fork)

Quickly convert `speech` or `singing` into another person's timbre while keeping the content,
rhythm and delivery intact.

This is a fork of [billwuhao/ComfyUI_Seed-VC](https://github.com/billwuhao/ComfyUI_Seed-VC)
(Apache-2.0). The node itself is unchanged; this fork fixes several issues that stop the node
from loading on current setups, and keeps the fixes in its own repository so an upstream
update cannot silently overwrite them.

## What is different from upstream

1. **Checkpoint discovery in both layouts.** Upstream hardcodes `models/TTS/Seed-VC`. Other
   voice packs on the same machine (e.g. Comfyui-YuE2-T8) keep the identical weights in
   `models/Seed-VC`, so one of the two packs was always guaranteed to fail with
   `FileNotFoundError`. This fork probes `models/Seed-VC`, `models/TTS/Seed-VC` and the
   lowercase variants, and uses the first directory that holds all four weight files.
   No junctions and no 1.4 GB copies.
2. **huggingface_hub 1.x compatibility.** `huggingface_hub` 1.33 no longer passes `proxies`
   / `resume_download` to `_from_pretrained()`, which made the bundled BigVGAN raise
   `TypeError: BigVGAN._from_pretrained() missing 2 required keyword-only arguments`.
   Both are now optional, and the same deprecated kwargs are gone from `hf_hub_download()`.
3. **Lazy matplotlib import.** `bigvgan/utils.py` imported matplotlib at module level for two
   plotting helpers that inference never calls. matplotlib builds a font cache on import,
   which stalls for minutes when the cache directory is not writable (containers, restricted
   accounts, sandboxes). It is now imported inside the plotting functions, so
   `import bigvgan` is fast again.
4. **Node category renamed** from `🎤MW/MW-Seed-VC` to `dsai/Seed-VC`. Node names, inputs and
   outputs are untouched, so existing workflows keep working.

## Measured on an RTX 5070 Ti (16 GB)

| | |
|---|---|
| Model load | 10.9 s |
| Resident VRAM | 2.87 GB |
| Peak VRAM | 3.53 GB (4.13 GB reserved) |
| 20 s clip converted | 20.4 s (RTF ≈ 1.02) |
| Output | 44.1 kHz |

At RTF 1.02, a 10-minute narration takes roughly 11 minutes. VRAM use leaves ample headroom,
so it can share the GPU with ComfyUI.

## Install

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/dsAI-Q/dsai_Seed-VC.git
cd dsai_Seed-VC
pip install -r requirements.txt
# python_embeded:
# ./python_embeded/python.exe -m pip install -r requirements.txt
```

Remove the upstream `ComfyUI_Seed-VC` first — both register the node name `SeedVCRun`, so
installing both makes them overwrite each other. Keeping the name is intentional: workflow
JSON files stay compatible.

Restart ComfyUI; the node appears under **`dsai/Seed-VC`**.

## Models

Weight files (either `ComfyUI/models/Seed-VC` or `ComfyUI/models/TTS/Seed-VC`):

- `DiT_seed_v2_uvit_whisper_base_f0_44k_bigvgan_pruned_ft_ema.pth`
- `DiT_seed_v2_uvit_whisper_small_wavenet_bigvgan_pruned.pth`
- `campplus_cn_common.bin`
- `rmvpe.pt`

Auxiliary models, under `ComfyUI/models/TTS/`:

- `bigvgan_v2_22khz_80band_256x/` (`bigvgan_generator.pt`, `config.json`)
- `bigvgan_v2_44khz_128band_512x/` (`bigvgan_generator.pt`, `config.json`)
- `whisper-small/` (`model.safetensors` plus the small JSON files)

Download links are listed in [README-CN.md](README-CN.md).

## Limitations

- **Pronunciation is not changed.** Seed-VC only swaps timbre; slurred words or mispronounced
  syllables have to be re-recorded.
- Long audio is processed in 30-second windows with short crossfades at the seams.
- `f0_condition` uses the 44 kHz model: slightly slower, noticeably better detail.

## License and credits

- This fork: Apache-2.0, see [LICENSE](LICENSE); changes are recorded in [NOTICE](NOTICE).
- Upstream node: [billwuhao/ComfyUI_Seed-VC](https://github.com/billwuhao/ComfyUI_Seed-VC) (Apache-2.0)
- Model: [Plachtaa/seed-vc](https://github.com/Plachtaa/seed-vc)
- Vocoder: [NVIDIA/BigVGAN](https://github.com/NVIDIA/BigVGAN) (MIT), [jik876/hifi-gan](https://github.com/jik876/hifi-gan) (MIT)
- Pitch: RMVPE. Speaker embedding: CAMPPlus (FunASR).

Not affiliated with or endorsed by the upstream authors.
