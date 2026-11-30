[中文](README-CN.md) | [English](README.md)

# dsai_Seed-VC —— ComfyUI 的 Seed-VC 变声节点（dsai 修复版）

非常快速地把 `语音` 或 `歌声` 换成另一个人的音色，**保留内容、节奏和语气**。

本仓库是 [billwuhao/ComfyUI_Seed-VC](https://github.com/billwuhao/ComfyUI_Seed-VC) 的衍生版（Apache-2.0）。
上游功能保持不变，只修掉了几处在新环境下会直接导致节点跑不起来的问题，并把参数留在自己的仓库里，避免升级覆盖。

---

## 和上游的差异

### 1. 模型目录双路径探测

上游把权重路径写死成 `ComfyUI/models/TTS/Seed-VC`，但同机的其他变声类插件（例如 Comfyui-YuE2-T8）
普遍把同一份权重放在 `models/Seed-VC`。两份权重是同一个东西，只是路径不同，结果就是「装了两套插件，
其中一套必然报 FileNotFoundError」。

本版会依次探测：

```
ComfyUI/models/Seed-VC
ComfyUI/models/TTS/Seed-VC
ComfyUI/models/seed-vc
ComfyUI/models/TTS/seed-vc
```

命中第一个「四个权重文件齐全」的目录就用，**不需要重建目录链接、不需要复制 1.4GB 权重**。

### 2. 兼容 huggingface_hub 1.x（新版报 TypeError）

`huggingface_hub` 1.33 起不再向 `_from_pretrained()` 传 `proxies` / `resume_download`，
而插件内置的 BigVGAN 仍是旧签名，于是加载时直接崩：

```
TypeError: BigVGAN._from_pretrained() missing 2 required keyword-only arguments:
           'proxies' and 'resume_download'
```

本版把这两个参数改为可选，并删掉 `hf_hub_download()` 里同名的废弃参数。

### 3. matplotlib 延迟导入（避免导入卡死）

`seed_vc/modules/bigvgan/utils.py` 在上游是在模块顶层 `import matplotlib`，而它只被两个画图函数
用到，推理根本不需要。matplotlib 首次导入要建字体缓存：正常机器多花几秒，**缓存目录不可写时会反复
重建、卡住好几分钟**（容器、受限账号、部分沙箱环境都会踩）。

本版改为在绘图函数内部按需导入，`import bigvgan` 恢复成秒级。

### 4. 节点分类改名

节点分类由 `🎤MW/MW-Seed-VC` 改为 `dsai/Seed-VC`，其余节点名、输入输出**完全不变**，
已有工作流可以直接沿用。

---

## 实测数据（RTX 5070 Ti 16GB）

| 项目 | 数值 |
|---|---|
| 模型加载 | 10.9 s |
| 常驻显存 | 2.87 GB |
| 峰值显存 | 3.53 GB（保留 4.13 GB） |
| 20 s 音频转换 | 20.4 s（RTF ≈ 1.02） |
| 输出 | 44.1 kHz |

按 RTF 1.02 估算：10 分钟（600 s）口播约需 **11 分钟**转换；显存占用远低于 16GB，可与 ComfyUI 同时运行。

---

## 安装

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/dsAI-Q/dsai_Seed-VC.git
cd dsai_Seed-VC
pip install -r requirements.txt
# python_embeded 环境：
# ./python_embeded/python.exe -m pip install -r requirements.txt
```

⚠️ **如果已经装了上游的 `ComfyUI_Seed-VC`，请先删掉它再装本仓库**：两个插件的节点同名
（`SeedVCRun`），同时存在会互相覆盖。保留同名是为了让你已有的工作流 JSON 不用改。

装完重启 ComfyUI，节点出现在 **`dsai/Seed-VC`** 分类下。

---

## 模型下载

### 权重文件（放 `ComfyUI/models/Seed-VC` 或 `ComfyUI/models/TTS/Seed-VC` 均可）

- [DiT_seed_v2_uvit_whisper_base_f0_44k_bigvgan_pruned_ft_ema.pth](https://huggingface.co/Plachta/Seed-VC/blob/main/DiT_seed_v2_uvit_whisper_base_f0_44k_bigvgan_pruned_ft_ema.pth)
- [DiT_seed_v2_uvit_whisper_small_wavenet_bigvgan_pruned.pth](https://huggingface.co/Plachta/Seed-VC/blob/main/DiT_seed_v2_uvit_whisper_small_wavenet_bigvgan_pruned.pth)
- [campplus_cn_common.bin](https://huggingface.co/funasr/campplus/blob/main/campplus_cn_common.bin)
- [rmvpe.pt](https://huggingface.co/lj1995/VoiceConversionWebUI/blob/main/rmvpe.pt)

```
Seed-VC/
    campplus_cn_common.bin
    DiT_seed_v2_uvit_whisper_base_f0_44k_bigvgan_pruned_ft_ema.pth
    DiT_seed_v2_uvit_whisper_small_wavenet_bigvgan_pruned.pth
    rmvpe.pt
```

### 辅助模型（放 `ComfyUI/models/TTS/` 下，与路径探测无关）

- [bigvgan_v2_22khz_80band_256x](https://huggingface.co/nvidia/bigvgan_v2_22khz_80band_256x/tree/main) —— 只需 `bigvgan_generator.pt` 与 `config.json`
- [bigvgan_v2_44khz_128band_512x](https://huggingface.co/nvidia/bigvgan_v2_44khz_128band_512x/tree/main) —— 只需 `bigvgan_generator.pt` 与 `config.json`
- [whisper-small](https://huggingface.co/openai/whisper-small/tree/main) —— 只需 `model.safetensors` 与各 `.json` 小文件

```
TTS/
├── bigvgan_v2_22khz_80band_256x/
│   ├── bigvgan_generator.pt
│   └── config.json
├── bigvgan_v2_44khz_128band_512x/
│   ├── bigvgan_generator.pt
│   └── config.json
└── whisper-small/
    ├── model.safetensors
    └── *.json
```

---

## 参数

| 参数 | 说明 |
|---|---|
| `source_audio` | 要转换的源音频（你想保留内容的那段） |
| `ref_audio` | 目标音色参考音频，建议 10–25 秒干净人声 |
| `steps` | 扩散步数，默认 10；调高更细腻但更慢 |
| `speed` | 语速系数，默认 1.0 |
| `inference_cfg_rate` | CFG 强度，默认 0.7 |
| `f0_condition` | 是否用 F0 条件模型（44k，音高跟随更好，歌声/情绪起伏大时开） |
| `auto_f0_adjust` | 自动把参考音高平移到源音域 |
| `pitch_shift` | 半音移调 |
| `unload_model` | 跑完释放显存 |

---

## 已知限制

- **不改变发音**：Seed-VC 只换音色，吐字不清、吞音、念错字它修不了，这类要局部重念。
- 长音频按 30 秒窗口分块处理，块缝处有极短交叉淡化，不影响听感。
- `f0_condition` 用 44k 模型，比 22.05k 慢一些，但音色细节明显更好。

---

## 许可与致谢

- 本仓库：Apache-2.0（见 [LICENSE](LICENSE)），修改点记录见 [NOTICE](NOTICE)。
- 上游节点：[billwuhao/ComfyUI_Seed-VC](https://github.com/billwuhao/ComfyUI_Seed-VC)（Apache-2.0）
- 变声模型：[Plachtaa/seed-vc](https://github.com/Plachtaa/seed-vc)
- 声码器：[NVIDIA/BigVGAN](https://github.com/NVIDIA/BigVGAN)（MIT）、[jik876/hifi-gan](https://github.com/jik876/hifi-gan)（MIT）
- 音高提取：RMVPE；说话人特征：CAMPPlus（FunASR）

本项目与上述作者无隶属关系，也未获得其背书；衍生与修改由 dsAI-Q 完成。
