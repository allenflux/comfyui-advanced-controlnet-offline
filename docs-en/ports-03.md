# Advanced ControlNet · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Reference Preproccessor 🛂🅐🅒🅝](#node-21) | `ACN_ReferencePreprocessor` | 3 / 0 | `IMAGE` |
| [Load SparseCtrl Model 🛂🅐🅒🅝](#node-22) | `ACN_SparseCtrlLoaderAdvanced` | 4 / 6 | `CONTROL_NET` |
| [SparseCtrl Index Method 🛂🅐🅒🅝](#node-23) | `ACN_SparseCtrlIndexMethodNode` | 1 / 0 | `SPARSE_METHOD` |
| [SparseCtrl Spread Method 🛂🅐🅒🅝](#node-24) | `ACN_SparseCtrlSpreadMethodNode` | 1 / 0 | `SPARSE_METHOD` |
| [🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝](#node-25) | `ACN_SparseCtrlMergedLoaderAdvanced` | 5 / 2 | `CONTROL_NET` |
| [SparseCtrl Weight Extras 🛂🅐🅒🅝](#node-26) | `ACN_SparseCtrlWeightExtras` | 0 / 4 | `CN_WEIGHTS_EXTRAS` |
| [RGB SparseCtrl 🛂🅐🅒🅝](#node-27) | `ACN_SparseCtrlRGBPreprocessor` | 3 / 0 | `IMAGE` |
| [Latent Keyframe From List 🛂🅐🅒🅝](#node-28) | `LatentKeyframeBatchedGroup` | 1 / 2 | `LATENT_KEYFRAME` |
| [Latent Keyframe Group 🛂🅐🅒🅝](#node-29) | `LatentKeyframeGroup` | 1 / 3 | `LATENT_KEYFRAME` |
| [Latent Keyframe Interp. 🛂🅐🅒🅝](#node-30) | `LatentKeyframeTiming` | 5 / 2 | `LATENT_KEYFRAME` |

<a name="node-21"></a>

### Reference Preproccessor 🛂🅐🅒🅝

Workflow ID `ACN_ReferencePreprocessor` · Menu `Adv-ControlNet 🛂🅐🅒🅝/Reference/preprocess`

![Reference Preproccessor 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `vae` | `VAE` | VAE |
| Required | `latent_size` | `LATENT` | Latent samples |
| Output 1 | `proc_IMAGE` | `IMAGE` | Image batch |

<a name="node-22"></a>

### Load SparseCtrl Model 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlLoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

![Load SparseCtrl Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sparsectrl_name` | `COMBO` | Dropdown |
| Required | `use_motion` | `BOOLEAN` | Boolean |
| Required | `motion_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `motion_scale` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_method` | `SPARSE_METHOD` | — |
| Optional | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| Optional | `context_aware` | `COMBO` | Dropdown |
| Optional | `sparse_hint_mult` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_nonhint_mult` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_mask_mult` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-23"></a>

### SparseCtrl Index Method 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlIndexMethodNode` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

![SparseCtrl Index Method 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `indexes` | `STRING` | Text |
| Output 1 | `SPARSE_METHOD` | `SPARSE_METHOD` | — |

<a name="node-24"></a>

### SparseCtrl Spread Method 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlSpreadMethodNode` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

![SparseCtrl Spread Method 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `spread` | `COMBO` | Dropdown |
| Output 1 | `SPARSE_METHOD` | `SPARSE_METHOD` | — |

<a name="node-25"></a>

### 🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlMergedLoaderAdvanced` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/experimental`

![🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sparsectrl_name` | `COMBO` | Dropdown |
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `use_motion` | `BOOLEAN` | Boolean |
| Required | `motion_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `motion_scale` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_method` | `SPARSE_METHOD` | — |
| Optional | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-26"></a>

### SparseCtrl Weight Extras 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlWeightExtras` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/extras`

![SparseCtrl Weight Extras 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| Optional | `sparse_hint_mult` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_nonhint_mult` | `FLOAT` | 0.0 to 10.0 |
| Optional | `sparse_mask_mult` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

<a name="node-27"></a>

### RGB SparseCtrl 🛂🅐🅒🅝

Workflow ID `ACN_SparseCtrlRGBPreprocessor` · Menu `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/preprocess`

![RGB SparseCtrl 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `vae` | `VAE` | VAE |
| Required | `latent_size` | `LATENT` | Latent samples |
| Output 1 | `proc_IMAGE` | `IMAGE` | Image batch |

<a name="node-28"></a>

### Latent Keyframe From List 🛂🅐🅒🅝

Workflow ID `LatentKeyframeBatchedGroup` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Latent Keyframe From List 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `float_strengths` | `FLOAT` | Connected input |
| Optional | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| Optional | `print_keyframes` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-29"></a>

### Latent Keyframe Group 🛂🅐🅒🅝

Workflow ID `LatentKeyframeGroup` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Latent Keyframe Group 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index_strengths` | `STRING` | Text |
| Optional | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| Optional | `latent_optional` | `LATENT` | Latent samples |
| Optional | `print_keyframes` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-30"></a>

### Latent Keyframe Interp. 🛂🅐🅒🅝

Workflow ID `LatentKeyframeTiming` · Menu `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

![Latent Keyframe Interp. 🛂🅐🅒🅝 · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_index_from` | `INT` | Integer |
| Required | `batch_index_to_excl` | `INT` | Integer |
| Required | `strength_from` | `FLOAT` | 0.0 to 10.0 |
| Required | `strength_to` | `FLOAT` | 0.0 to 10.0 |
| Required | `interpolation` | `COMBO` | Dropdown |
| Optional | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| Optional | `print_keyframes` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
