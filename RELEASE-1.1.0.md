## dsai_Seed-VC v1.1.0

First release of the dsai fork. The node itself is unchanged from
[billwuhao/ComfyUI_Seed-VC](https://github.com/billwuhao/ComfyUI_Seed-VC) v1.0.1;
this release fixes three issues that stopped it from loading on current setups and
renames the category so the fixes live in a repository that upstream updates
cannot overwrite.

### 修了什么

**1. 模型目录双路径探测**

上游把权重路径写死成 `models/TTS/Seed-VC`。同机的其他变声插件（例如 Comfyui-YuE2-T8）
把同一份权重放在 `models/Seed-VC`，于是两套插件里必然有一套报 `FileNotFoundError`。
现在依次探测下面四个位置，用第一个「四个权重文件齐全」的目录：

```
ComfyUI/models/Seed-VC
ComfyUI/models/TTS/Seed-VC
ComfyUI/models/seed-vc
ComfyUI/models/TTS/seed-vc
```

不需要建目录链接，也不需要复制 1.4 GB 权重。

**2. 兼容 huggingface_hub 1.x**

`huggingface_hub` 1.33 起不再向 `_from_pretrained()` 传 `proxies` / `resume_download`，
插件内置的 BigVGAN 仍是旧签名，加载时直接崩：

```
TypeError: BigVGAN._from_pretrained() missing 2 required keyword-only arguments:
           'proxies' and 'resume_download'
```

两参数改为可选，并移除 `hf_hub_download()` 中同名的废弃参数。

**3. matplotlib 延迟导入**

`seed_vc/modules/bigvgan/utils.py` 在模块顶层 `import matplotlib`，而它只被两个画图函数
用到。matplotlib 首次导入要建字体缓存：正常机器几秒，**缓存目录不可写时会反复重建、卡住
好几分钟**。现在改为在绘图函数内部按需导入。

**4. 节点分类改名**

`🎤MW/MW-Seed-VC` → `dsai/Seed-VC`。节点类名 `SeedVCRun`、输入输出全部不变，
已有工作流 JSON 可以直接沿用。

### 实测（RTX 5070 Ti 16GB）

| 项目 | 数值 |
|---|---|
| 模型加载 | 8.9 s |
| 常驻显存 | 2.87 GB |
| 峰值显存 | 3.53 GB（保留 4.13 GB） |
| 20 s 音频转换 | 17.7 s（RTF ≈ 0.885） |
| 输出 | 44.1 kHz |

按 RTF 0.885 估算，10 分钟口播约需 9 分钟转换，显存足够与 ComfyUI 同时运行。

### 安装

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/dsAI-Q/dsai_Seed-VC.git
cd dsai_Seed-VC
pip install -r requirements.txt
```

先删除上游 `ComfyUI_Seed-VC`：两者注册的节点同名（`SeedVCRun`），同时存在会互相覆盖。

模型放置与下载链接见 [README-CN.md](https://github.com/dsAI-Q/dsai_Seed-VC/blob/main/README-CN.md)。

### 许可

Apache-2.0（衍生自 billwuhao/ComfyUI_Seed-VC）。修改点记录在
[NOTICE](https://github.com/dsAI-Q/dsai_Seed-VC/blob/main/NOTICE)。
模型来自 [Plachtaa/seed-vc](https://github.com/Plachtaa/seed-vc)，
声码器 [NVIDIA/BigVGAN](https://github.com/NVIDIA/BigVGAN)（MIT）。
