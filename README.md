<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Advanced ControlNet · 用关键帧分层调节构图约束强度"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/006-latent-keyframes.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

按采样阶段和模型层调整 ControlNet 的作用强度。可先用关键帧指定控制信号何时生效，再按层分配权重，让前期构图与后期细节使用不同的约束。

## 使用示例

![载入控制模型 → 设定关键帧强度 → 调整各层权重 → 输出采样条件](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.6.4**　·　**46** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-advanced-controlnet-offline@1.6.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Apply Advanced ControlNet 🛂🅐🅒🅝**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Advanced ControlNet 🛂🅐🅒🅝](docs-cn/ports-01.md#node-1) | `ACN_AdvancedControlNetApply` | 7 / 6 | `CONDITIONING` · `MODEL` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](docs-cn/ports-01.md#node-2) | `ACN_AdvancedControlNetApplySingle` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [ControlNet Custom Weights 🛂🅐🅒🅝](docs-cn/ports-01.md#node-3) | `CustomControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights 🛂🅐🅒🅝](docs-cn/ports-01.md#node-4) | `SoftControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](docs-cn/ports-01.md#node-5) | `DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](docs-cn/ports-01.md#node-6) | `ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [Scaled Soft Weights 🛂🅐🅒🅝](docs-cn/ports-01.md#node-7) | `ScaledSoftControlNetWeights` | 2 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](docs-cn/ports-01.md#node-8) | `CustomT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](docs-cn/ports-01.md#node-9) | `SoftT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [🚫Load Images \[DEPRECATED\] 🛂🅐🅒🅝](docs-cn/ports-01.md#node-10) | `LoadImagesFromDirectory` | 1 / 2 | `IMAGE` · `MASK` · `INT` |
| [Apply Advanced ControlNet 🛂🅐🅒🅝](docs-cn/ports-02.md#node-11) | `ACN_AdvancedControlNetApply_v2` | 7 / 6 | `CONDITIONING` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](docs-cn/ports-02.md#node-12) | `ACN_AdvancedControlNetApplySingle_v2` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](docs-cn/ports-02.md#node-13) | `ACN_DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](docs-cn/ports-02.md#node-14) | `ACN_ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [ControlNet++ Input 🛂🅐🅒🅝](docs-cn/ports-02.md#node-15) | `ACN_ControlNet++InputNode` | 2 / 1 | `PLUS_INPUT` |
| [Load ControlNet++ Model (Multi) 🛂🅐🅒🅝](docs-cn/ports-02.md#node-16) | `ACN_ControlNet++LoaderAdvanced` | 2 / 0 | `CONTROL_NET` · `IMAGE` |
| [Load ControlNet++ Model (Single) 🛂🅐🅒🅝](docs-cn/ports-02.md#node-17) | `ACN_ControlNet++LoaderSingle` | 2 / 0 | `CONTROL_NET` |
| [Load CtrLoRA Model 🛂🅐🅒🅝](docs-cn/ports-02.md#node-18) | `ACN_CtrLoRALoader` | 2 / 0 | `CONTROL_NET` |
| [Reference ControlNet (Finetune) 🛂🅐🅒🅝](docs-cn/ports-02.md#node-19) | `ACN_ReferenceControlNetFinetune` | 6 / 0 | `CONTROL_NET` |
| [Reference ControlNet 🛂🅐🅒🅝](docs-cn/ports-02.md#node-20) | `ACN_ReferenceControlNet` | 3 / 0 | `CONTROL_NET` |
| [Reference Preproccessor 🛂🅐🅒🅝](docs-cn/ports-03.md#node-21) | `ACN_ReferencePreprocessor` | 3 / 0 | `IMAGE` |
| [Load SparseCtrl Model 🛂🅐🅒🅝](docs-cn/ports-03.md#node-22) | `ACN_SparseCtrlLoaderAdvanced` | 4 / 6 | `CONTROL_NET` |
| [SparseCtrl Index Method 🛂🅐🅒🅝](docs-cn/ports-03.md#node-23) | `ACN_SparseCtrlIndexMethodNode` | 1 / 0 | `SPARSE_METHOD` |
| [SparseCtrl Spread Method 🛂🅐🅒🅝](docs-cn/ports-03.md#node-24) | `ACN_SparseCtrlSpreadMethodNode` | 1 / 0 | `SPARSE_METHOD` |
| [🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝](docs-cn/ports-03.md#node-25) | `ACN_SparseCtrlMergedLoaderAdvanced` | 5 / 2 | `CONTROL_NET` |
| [SparseCtrl Weight Extras 🛂🅐🅒🅝](docs-cn/ports-03.md#node-26) | `ACN_SparseCtrlWeightExtras` | 0 / 4 | `CN_WEIGHTS_EXTRAS` |
| [RGB SparseCtrl 🛂🅐🅒🅝](docs-cn/ports-03.md#node-27) | `ACN_SparseCtrlRGBPreprocessor` | 3 / 0 | `IMAGE` |
| [Latent Keyframe From List 🛂🅐🅒🅝](docs-cn/ports-03.md#node-28) | `LatentKeyframeBatchedGroup` | 1 / 2 | `LATENT_KEYFRAME` |
| [Latent Keyframe Group 🛂🅐🅒🅝](docs-cn/ports-03.md#node-29) | `LatentKeyframeGroup` | 1 / 3 | `LATENT_KEYFRAME` |
| [Latent Keyframe Interp. 🛂🅐🅒🅝](docs-cn/ports-03.md#node-30) | `LatentKeyframeTiming` | 5 / 2 | `LATENT_KEYFRAME` |
| [Latent Keyframe 🛂🅐🅒🅝](docs-cn/ports-04.md#node-31) | `LatentKeyframe` | 2 / 1 | `LATENT_KEYFRAME` |
| [Timestep Keyframe From List 🛂🅐🅒🅝](docs-cn/ports-04.md#node-32) | `ACN_TimestepKeyframeFromStrengthList` | 3 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe Interp. 🛂🅐🅒🅝](docs-cn/ports-04.md#node-33) | `ACN_TimestepKeyframeInterpolation` | 6 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe 🛂🅐🅒🅝](docs-cn/ports-04.md#node-34) | `TimestepKeyframe` | 1 / 8 | `TIMESTEP_KEYFRAME` |
| [Load Anima LLLite Model 🛂🅐🅒🅝](docs-cn/ports-04.md#node-35) | `ACN_AnimaLLLiteLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [Default Weights 🛂🅐🅒🅝](docs-cn/ports-04.md#node-36) | `ACN_DefaultUniversalWeights` | 0 / 1 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Masked Weights 🛂🅐🅒🅝](docs-cn/ports-04.md#node-37) | `ScaledSoftMaskedUniversalWeights` | 3 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Weights 🛂🅐🅒🅝](docs-cn/ports-04.md#node-38) | `ACN_ScaledSoftControlNetWeights` | 1 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[Anima\] 🛂🅐🅒🅝](docs-cn/ports-04.md#node-39) | `ACN_CustomControlNetWeightsAnima` | 28 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[Flux\] 🛂🅐🅒🅝](docs-cn/ports-04.md#node-40) | `ACN_CustomControlNetWeightsFlux` | 19 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝](docs-cn/ports-05.md#node-41) | `ACN_CustomControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝](docs-cn/ports-05.md#node-42) | `ACN_SoftControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](docs-cn/ports-05.md#node-43) | `ACN_CustomT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](docs-cn/ports-05.md#node-44) | `ACN_SoftT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Anima LLLite Extras 🛂🅐🅒🅝](docs-cn/ports-05.md#node-45) | `ACN_AnimaLLLiteExtras` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |
| [Middle Weight Extras 🛂🅐🅒🅝](docs-cn/ports-05.md#node-46) | `ACN_ExtrasMiddleMult` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-advanced-controlnet-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Advanced-ControlNet](https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
