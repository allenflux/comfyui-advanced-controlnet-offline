# Advanced ControlNet

[简体中文](README.md) · English

## About

Schedule ControlNet guidance across sampling steps and assign different weights to individual model layers.

**Features**

- Define when guidance starts and ends during sampling
- Interpolate guidance strength between keyframes
- Use per-layer weights, spatial masks and latent keyframes

<a name="catalog"></a>

[Browse all 46 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Schedule ControlNet guidance with keyframes</summary>

1. Load a ControlNet model.
2. Set guidance at keyframes.
3. Adjust per-layer weights.
4. Output conditioning for sampling.

Nodes · [Load Advanced ControlNet Model 🛂🅐🅒🅝](docs-en/ports-02.md#node-14) · [Timestep Keyframe 🛂🅐🅒🅝](docs-en/ports-04.md#node-34) · [Scaled Soft Weights 🛂🅐🅒🅝](docs-en/ports-04.md#node-38) · [Apply Advanced ControlNet 🛂🅐🅒🅝](docs-en/ports-02.md#node-11)

![Schedule ControlNet guidance with keyframes (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Advanced ControlNet Model 🛂🅐🅒🅝 wiring diagram](docs-cn/art/node-014.svg)

</details>

<details>
<summary>Linear keyframe ramp</summary>

Keyframe strength rises linearly from `0.25` to `1.0` across batch indices `0` through `3`.

Example node · [Latent Keyframe Interp. 🛂🅐🅒🅝](docs-en/ports-03.md#node-30)

![Linear keyframe ramp](docs-cn/art/node-030.svg)

</details>

## ComfyUI workflow

[Linear keyframe ramp · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/006-latent-keyframes.json)

The preview should contain `LatentKeyframeGroup`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-advanced-controlnet-offline@1.6.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Apply Advanced ControlNet 🛂🅐🅒🅝`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
