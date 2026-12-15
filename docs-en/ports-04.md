# Advanced ControlNet · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Latent Keyframe 🛂🅐🅒🅝](#node-31) | `LatentKeyframe` | 2 / 1 | `LATENT_KEYFRAME` |
| [Timestep Keyframe From List 🛂🅐🅒🅝](#node-32) | `ACN_TimestepKeyframeFromStrengthList` | 3 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe Interp. 🛂🅐🅒🅝](#node-33) | `ACN_TimestepKeyframeInterpolation` | 6 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe 🛂🅐🅒🅝](#node-34) | `TimestepKeyframe` | 1 / 8 | `TIMESTEP_KEYFRAME` |
| [Load Anima LLLite Model 🛂🅐🅒🅝](#node-35) | `ACN_AnimaLLLiteLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [Default Weights 🛂🅐🅒🅝](#node-36) | `ACN_DefaultUniversalWeights` | 0 / 1 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Masked Weights 🛂🅐🅒🅝](#node-37) | `ScaledSoftMaskedUniversalWeights` | 3 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Weights 🛂🅐🅒🅝](#node-38) | `ACN_ScaledSoftControlNetWeights` | 1 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[Anima\] 🛂🅐🅒🅝](#node-39) | `ACN_CustomControlNetWeightsAnima` | 28 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[Flux\] 🛂🅐🅒🅝](#node-40) | `ACN_CustomControlNetWeightsFlux` | 19 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |

<a name="node-31"></a>

### Latent Keyframe 🛂🅐🅒🅝

Workflow ID `LatentKeyframe` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Latent Keyframe 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_index` | `INT` | Integer |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| Output 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-32"></a>

### Timestep Keyframe From List 🛂🅐🅒🅝

Workflow ID `ACN_TimestepKeyframeFromStrengthList` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Timestep Keyframe From List 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `float_strengths` | `FLOAT` | Connected input |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Optional | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| Optional | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| Optional | `null_latent_kf_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `inherit_missing` | `BOOLEAN` | Boolean |
| Optional | `mask_optional` | `MASK` | Mask |
| Optional | `print_keyframes` | `BOOLEAN` | Boolean |
| Output 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-33"></a>

### Timestep Keyframe Interp. 🛂🅐🅒🅝

Workflow ID `ACN_TimestepKeyframeInterpolation` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Timestep Keyframe Interp. 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `strength_start` | `FLOAT` | 0.0 to 10.0 |
| Required | `strength_end` | `FLOAT` | 0.0 to 10.0 |
| Required | `interpolation` | `COMBO` | Dropdown |
| Required | `intervals` | `INT` | 2 to 100 |
| Optional | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Optional | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| Optional | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| Optional | `null_latent_kf_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `inherit_missing` | `BOOLEAN` | Boolean |
| Optional | `mask_optional` | `MASK` | Mask |
| Optional | `print_keyframes` | `BOOLEAN` | Boolean |
| Output 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-34"></a>

### Timestep Keyframe 🛂🅐🅒🅝

Workflow ID `TimestepKeyframe` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Timestep Keyframe 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Optional | `strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| Optional | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| Optional | `null_latent_kf_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `inherit_missing` | `BOOLEAN` | Boolean |
| Optional | `guarantee_steps` | `INT` | Integer |
| Optional | `mask_optional` | `MASK` | Mask |
| Output 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-35"></a>

### Load Anima LLLite Model 🛂🅐🅒🅝

Workflow ID `ACN_AnimaLLLiteLoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝/loaders`

![Load Anima LLLite Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_patch` | `COMBO` | Dropdown |
| Optional | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-36"></a>

### Default Weights 🛂🅐🅒🅝

Workflow ID `ACN_DefaultUniversalWeights` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights`

![Default Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-37"></a>

### Scaled Soft Masked Weights 🛂🅐🅒🅝

Workflow ID `ScaledSoftMaskedUniversalWeights` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights`

![Scaled Soft Masked Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `min_base_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Required | `max_base_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-38"></a>

### Scaled Soft Weights 🛂🅐🅒🅝

Workflow ID `ACN_ScaledSoftControlNetWeights` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights`

![Scaled Soft Weights 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-39"></a>

### ControlNet Custom Weights \[Anima\] 🛂🅐🅒🅝

Workflow ID `ACN_CustomControlNetWeightsAnima` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

![ControlNet Custom Weights (Anima) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `block_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_3` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_4` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_5` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_6` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_7` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_8` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_9` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_12` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_13` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_14` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_15` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_16` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_17` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_18` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_19` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_20` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_21` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_22` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_23` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_24` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_25` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_26` | `FLOAT` | 0.0 to 10.0 |
| Required | `block_27` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-40"></a>

### ControlNet Custom Weights \[Flux\] 🛂🅐🅒🅝

Workflow ID `ACN_CustomControlNetWeightsFlux` · Menu `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

![ControlNet Custom Weights (Flux) 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_0` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_1` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_2` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_3` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_4` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_5` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_6` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_7` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_8` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_9` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_10` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_11` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_12` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_13` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_14` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_15` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_16` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_17` | `FLOAT` | 0.0 to 10.0 |
| Required | `input_18` | `FLOAT` | 0.0 to 10.0 |
| Optional | `uncond_multiplier` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Output 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| Output 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
