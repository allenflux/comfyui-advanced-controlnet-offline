# Advanced ControlNet

简体中文 · [English](README.en.md)

## 简介

按采样阶段和模型层调整 ControlNet 的作用强度。

**主要功能**

- 按采样进度设定控制信号的起止位置
- 用关键帧插值调整各阶段的控制强度
- 支持分层权重、区域蒙版与潜变量关键帧

<a name="catalog"></a>

[查看全部 46 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按关键帧调整控制强度</summary>

用关键帧设定 ControlNet 的生效时段，再为各层分配权重。例如，在采样前期加强构图约束，后期逐步减弱，观察纹理变化。

相关节点　[Load Advanced ControlNet Model 🛂🅐🅒🅝](docs-cn/ports-02.md#node-14) · [Timestep Keyframe 🛂🅐🅒🅝](docs-cn/ports-04.md#node-34) · [Scaled Soft Weights 🛂🅐🅒🅝](docs-cn/ports-04.md#node-38) · [Apply Advanced ControlNet 🛂🅐🅒🅝](docs-cn/ports-02.md#node-11)

![按关键帧调整控制强度](docs-cn/art/workflow.svg)

![Load Advanced ControlNet Model 🛂🅐🅒🅝 接线图](docs-cn/art/node-014.svg)

</details>

<details>
<summary>关键帧强度渐变</summary>

在批次索引 `0` 至 `3` 之间，将关键帧强度从 `0.25` 线性提升到 `1.0`。

示例节点　[Latent Keyframe Interp. 🛂🅐🅒🅝](docs-cn/ports-03.md#node-30)

![关键帧强度渐变](docs-cn/art/node-030.svg)

</details>

## ComfyUI 工作流

[关键帧强度渐变 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/006-latent-keyframes.json)

预览文本应包含 `LatentKeyframeGroup`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-advanced-controlnet-offline@1.6.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Apply Advanced ControlNet 🛂🅐🅒🅝`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
