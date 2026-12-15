# Advanced ControlNet · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Advanced ControlNet 🛂🅐🅒🅝](#node-1) | `ACN_AdvancedControlNetApply` | 7 / 6 | `CONDITIONING` · `MODEL` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](#node-2) | `ACN_AdvancedControlNetApplySingle` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [ControlNet Custom Weights 🛂🅐🅒🅝](#node-3) | `CustomControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights 🛂🅐🅒🅝](#node-4) | `SoftControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](#node-5) | `DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](#node-6) | `ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [Scaled Soft Weights 🛂🅐🅒🅝](#node-7) | `ScaledSoftControlNetWeights` | 2 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](#node-8) | `CustomT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](#node-9) | `SoftT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [🚫Load Images \[DEPRECATED\] 🛂🅐🅒🅝](#node-10) | `LoadImagesFromDirectory` | 1 / 2 | `IMAGE` · `MASK` · `INT` |

<a name="node-1"></a>

### Apply Advanced ControlNet 🛂🅐🅒🅝

Workflow ID `ACN_AdvancedControlNetApply`

![Apply Advanced ControlNet 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask_optional` | `MASK` | Mask |
| Optional | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Optional | `latent_kf_override` | `LATENT_KEYFRAME` | — |
| Optional | `weights_override` | `CONTROL_NET_WEIGHTS` | — |
| Optional | `model_optional` | `MODEL` | Diffusion model |
| Optional | `vae_optional` | `VAE` | VAE |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `model_opt` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### Apply Advanced ControlNet(1) 🛂🅐🅒🅝

Workflow ID `ACN_AdvancedControlNetApplySingle`

![Apply Advanced ControlNet(1) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask_optional` | `MASK` | Mask |
| Optional | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Optional | `latent_kf_override` | `LATENT_KEYFRAME` | — |
| Optional | `weights_override` | `CONTROL_NET_WEIGHTS` | — |
| Optional | `model_optional` | `MODEL` | Diffusion model |
| Optional | `vae_optional` | `VAE` | VAE |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `model_opt` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### ControlNet Custom Weights 🛂🅐🅒🅝

Workflow ID `CustomControlNetWeights`

![ControlNet Custom Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weight_00` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_01` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_02` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_03` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_04` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_05` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_06` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_07` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_08` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_09` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_12` | `FLOAT` | 0.0 to 10.0 |
| Required | `flip_weights` | `BOOLEAN` | Boolean |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-4"></a>

### ControlNet Soft Weights 🛂🅐🅒🅝

Workflow ID `SoftControlNetWeights`

![ControlNet Soft Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weight_00` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_01` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_02` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_03` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_04` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_05` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_06` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_07` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_08` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_09` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_12` | `FLOAT` | 0.0 to 10.0 |
| Required | `flip_weights` | `BOOLEAN` | Boolean |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-5"></a>

### Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝

Workflow ID `DiffControlNetLoaderAdvanced`

![Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `control_net_name` | `COMBO` | Dropdown |
| Optional | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-6"></a>

### Load Advanced ControlNet Model 🛂🅐🅒🅝

Workflow ID `ControlNetLoaderAdvanced`

![Load Advanced ControlNet Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Optional | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-7"></a>

### Scaled Soft Weights 🛂🅐🅒🅝

Workflow ID `ScaledSoftControlNetWeights`

![Scaled Soft Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Required | `flip_weights` | `BOOLEAN` | Boolean |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-8"></a>

### T2IAdapter Custom Weights 🛂🅐🅒🅝

Workflow ID `CustomT2IAdapterWeights`

![T2IAdapter Custom Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weight_00` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_01` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_02` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_03` | `FLOAT` | 0.0 to 10.0 |
| Required | `flip_weights` | `BOOLEAN` | Boolean |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-9"></a>

### T2IAdapter Soft Weights 🛂🅐🅒🅝

Workflow ID `SoftT2IAdapterWeights`

![T2IAdapter Soft Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weight_00` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_01` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_02` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_03` | `FLOAT` | 0.0 to 10.0 |
| Required | `flip_weights` | `BOOLEAN` | Boolean |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-10"></a>

### 🚫Load Images \[DEPRECATED\] 🛂🅐🅒🅝

Workflow ID `LoadImagesFromDirectory`

![🚫Load Images (DEPRECATED) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `directory` | `STRING` | Text |
| Optional | `image_load_cap` | `INT` | Integer |
| Optional | `start_index` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `INT` | `INT` | Integer |

[Node index](nodes.md) · [Next](ports-02.md)
