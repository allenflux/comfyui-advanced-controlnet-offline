# Advanced ControlNet · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Advanced ControlNet 🛂🅐🅒🅝](#node-11) | `ACN_AdvancedControlNetApply_v2` | 7 / 6 | `CONDITIONING` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](#node-12) | `ACN_AdvancedControlNetApplySingle_v2` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](#node-13) | `ACN_DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](#node-14) | `ACN_ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [ControlNet++ Input 🛂🅐🅒🅝](#node-15) | `ACN_ControlNet++InputNode` | 2 / 1 | `PLUS_INPUT` |
| [Load ControlNet++ Model (Multi) 🛂🅐🅒🅝](#node-16) | `ACN_ControlNet++LoaderAdvanced` | 2 / 0 | `CONTROL_NET` · `IMAGE` |
| [Load ControlNet++ Model (Single) 🛂🅐🅒🅝](#node-17) | `ACN_ControlNet++LoaderSingle` | 2 / 0 | `CONTROL_NET` |
| [Load CtrLoRA Model 🛂🅐🅒🅝](#node-18) | `ACN_CtrLoRALoader` | 2 / 0 | `CONTROL_NET` |
| [Reference ControlNet (Finetune) 🛂🅐🅒🅝](#node-19) | `ACN_ReferenceControlNetFinetune` | 6 / 0 | `CONTROL_NET` |
| [Reference ControlNet 🛂🅐🅒🅝](#node-20) | `ACN_ReferenceControlNet` | 3 / 0 | `CONTROL_NET` |

<a name="node-11"></a>

### Apply Advanced ControlNet 🛂🅐🅒🅝

Workflow ID `ACN_AdvancedControlNetApply_v2` · Menu `Adv-ControlNet 🛂🅐🅒🅝`

![Apply Advanced ControlNet 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-011.svg)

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
| Optional | `vae_optional` | `VAE` | VAE |
| Optional | `inpaint_mask` | `MASK` | Mask |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |

<a name="node-12"></a>

### Apply Advanced ControlNet(1) 🛂🅐🅒🅝

Workflow ID `ACN_AdvancedControlNetApplySingle_v2` · Menu `Adv-ControlNet 🛂🅐🅒🅝`

![Apply Advanced ControlNet(1) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-012.svg)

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
| Optional | `vae_optional` | `VAE` | VAE |
| Optional | `inpaint_mask` | `MASK` | Mask |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `model_opt` | `MODEL` | Diffusion model |

<a name="node-13"></a>

### Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝

Workflow ID `ACN_DiffControlNetLoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝`

![Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `cnet` | `COMBO` | Dropdown |
| Optional | `_tk_opt` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-14"></a>

### Load Advanced ControlNet Model 🛂🅐🅒🅝

Workflow ID `ACN_ControlNetLoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝`

![Load Advanced ControlNet Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cnet` | `COMBO` | Dropdown |
| Optional | `_tk_opt` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-15"></a>

### ControlNet++ Input 🛂🅐🅒🅝

Workflow ID `ACN_ControlNet++InputNode` · Menu `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![ControlNet++ Input 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `control_type` | `COMBO` | Dropdown |
| Optional | `prev_plus_input` | `PLUS_INPUT` | — |
| Output 1 | `PLUS_INPUT` | `PLUS_INPUT` | — |

<a name="node-16"></a>

### Load ControlNet++ Model (Multi) 🛂🅐🅒🅝

Workflow ID `ACN_ControlNet++LoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![Load ControlNet++ Model (Multi) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `plus_input` | `PLUS_INPUT` | — |
| Required | `name` | `COMBO` | Dropdown |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |
| Output 2 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-17"></a>

### Load ControlNet++ Model (Single) 🛂🅐🅒🅝

Workflow ID `ACN_ControlNet++LoaderSingle` · Menu `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![Load ControlNet++ Model (Single) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `name` | `COMBO` | Dropdown |
| Required | `control_type` | `COMBO` | Dropdown |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-18"></a>

### Load CtrLoRA Model 🛂🅐🅒🅝

Workflow ID `ACN_CtrLoRALoader` · Menu `Adv-ControlNet 🛂🅐🅒🅝/CtrLoRA`

![Load CtrLoRA Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base` | `COMBO` | Dropdown |
| Required | `lora` | `COMBO` | Dropdown |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-19"></a>

### Reference ControlNet (Finetune) 🛂🅐🅒🅝

Workflow ID `ACN_ReferenceControlNetFinetune` · Menu `Adv-ControlNet 🛂🅐🅒🅝/Reference`

![Reference ControlNet (Finetune) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `attn_style_fidelity` | `FLOAT` | 0.0 to 1.0 |
| Required | `attn_ref_weight` | `FLOAT` | 0.0 to 1.0 |
| Required | `attn_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `adain_style_fidelity` | `FLOAT` | 0.0 to 1.0 |
| Required | `adain_ref_weight` | `FLOAT` | 0.0 to 1.0 |
| Required | `adain_strength` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-20"></a>

### Reference ControlNet 🛂🅐🅒🅝

Workflow ID `ACN_ReferenceControlNet` · Menu `Adv-ControlNet 🛂🅐🅒🅝/Reference`

![Reference ControlNet 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `reference_type` | `COMBO` | Dropdown |
| Required | `style_fidelity` | `FLOAT` | 0.0 to 1.0 |
| Required | `ref_weight` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
