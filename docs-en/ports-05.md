# Advanced ControlNet · Node reference

[Node index](nodes.md) · [Previous](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝](#node-41) | `ACN_CustomControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝](#node-42) | `ACN_SoftControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](#node-43) | `ACN_CustomT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](#node-44) | `ACN_SoftT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Anima LLLite Extras 🛂🅐🅒🅝](#node-45) | `ACN_AnimaLLLiteExtras` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |
| [Middle Weight Extras 🛂🅐🅒🅝](#node-46) | `ACN_ExtrasMiddleMult` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |

<a name="node-41"></a>

### ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝

Workflow ID `ACN_CustomControlNetWeightsSD15` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

![ControlNet Custom Weights (SD1.5) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `output_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_3` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_4` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_5` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_6` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_7` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_8` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_9` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `middle_0` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-42"></a>

### ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝

Workflow ID `ACN_SoftControlNetWeightsSD15` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

![ControlNet Soft Weights (SD1.5) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `output_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_3` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_4` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_5` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_6` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_7` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_8` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_9` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `output_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `middle_0` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-43"></a>

### T2IAdapter Custom Weights 🛂🅐🅒🅝

Workflow ID `ACN_CustomT2IAdapterWeights` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter`

![T2IAdapter Custom Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_3` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-44"></a>

### T2IAdapter Soft Weights 🛂🅐🅒🅝

Workflow ID `ACN_SoftT2IAdapterWeights` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter`

![T2IAdapter Soft Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_3` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-45"></a>

### Anima LLLite Extras 🛂🅐🅒🅝

Workflow ID `ACN_AnimaLLLiteExtras` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/extras`

![Anima LLLite Extras 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inpaint_mask` | `MASK` | Mask |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

<a name="node-46"></a>

### Middle Weight Extras 🛂🅐🅒🅝

Workflow ID `ACN_ExtrasMiddleMult` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/extras`

![Middle Weight Extras 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `middle_mult` | `FLOAT` | 0.0 to 10.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

[Node index](nodes.md) · [Previous](ports-04.md)
