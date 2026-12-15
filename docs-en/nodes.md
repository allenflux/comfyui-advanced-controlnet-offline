# Advanced ControlNet · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [Other](#group-1) (10)
- [Adv-ControlNet 🛂🅐🅒🅝](#group-2) (4)
- [Adv-ControlNet 🛂🅐🅒🅝/ControlNet++](#group-3) (3)
- [Adv-ControlNet 🛂🅐🅒🅝/CtrLoRA](#group-4) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/Reference](#group-5) (2)
- [Adv-ControlNet 🛂🅐🅒🅝/Reference/preprocess](#group-6) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl](#group-7) (3)
- [Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/experimental](#group-8) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/extras](#group-9) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/preprocess](#group-10) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/keyframes](#group-11) (7)
- [Adv-ControlNet 🛂🅐🅒🅝/loaders](#group-12) (1)
- [Adv-ControlNet 🛂🅐🅒🅝/weights](#group-13) (3)
- [Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet](#group-14) (4)
- [Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter](#group-15) (2)
- [Adv-ControlNet 🛂🅐🅒🅝/weights/extras](#group-16) (2)

</details>

<a name="group-1"></a>

### Other

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Advanced ControlNet 🛂🅐🅒🅝](ports-01.md#node-1) | `ACN_AdvancedControlNetApply` | 7 / 6 | `CONDITIONING` · `MODEL` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](ports-01.md#node-2) | `ACN_AdvancedControlNetApplySingle` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [ControlNet Custom Weights 🛂🅐🅒🅝](ports-01.md#node-3) | `CustomControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights 🛂🅐🅒🅝](ports-01.md#node-4) | `SoftControlNetWeights` | 14 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](ports-01.md#node-5) | `DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](ports-01.md#node-6) | `ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |
| [Scaled Soft Weights 🛂🅐🅒🅝](ports-01.md#node-7) | `ScaledSoftControlNetWeights` | 2 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](ports-01.md#node-8) | `CustomT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](ports-01.md#node-9) | `SoftT2IAdapterWeights` | 5 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [🚫Load Images \[DEPRECATED\] 🛂🅐🅒🅝](ports-01.md#node-10) | `LoadImagesFromDirectory` | 1 / 2 | `IMAGE` · `MASK` · `INT` |

<a name="group-2"></a>

### Adv-ControlNet 🛂🅐🅒🅝

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Advanced ControlNet 🛂🅐🅒🅝](ports-02.md#node-11) | `ACN_AdvancedControlNetApply_v2` | 7 / 6 | `CONDITIONING` |
| [Apply Advanced ControlNet(1) 🛂🅐🅒🅝](ports-02.md#node-12) | `ACN_AdvancedControlNetApplySingle_v2` | 6 / 6 | `CONDITIONING` · `MODEL` |
| [Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝](ports-02.md#node-13) | `ACN_DiffControlNetLoaderAdvanced` | 2 / 1 | `CONTROL_NET` |
| [Load Advanced ControlNet Model 🛂🅐🅒🅝](ports-02.md#node-14) | `ACN_ControlNetLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |

<a name="group-3"></a>

### Adv-ControlNet 🛂🅐🅒🅝/ControlNet++

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ControlNet++ Input 🛂🅐🅒🅝](ports-02.md#node-15) | `ACN_ControlNet++InputNode` | 2 / 1 | `PLUS_INPUT` |
| [Load ControlNet++ Model (Multi) 🛂🅐🅒🅝](ports-02.md#node-16) | `ACN_ControlNet++LoaderAdvanced` | 2 / 0 | `CONTROL_NET` · `IMAGE` |
| [Load ControlNet++ Model (Single) 🛂🅐🅒🅝](ports-02.md#node-17) | `ACN_ControlNet++LoaderSingle` | 2 / 0 | `CONTROL_NET` |

<a name="group-4"></a>

### Adv-ControlNet 🛂🅐🅒🅝/CtrLoRA

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load CtrLoRA Model 🛂🅐🅒🅝](ports-02.md#node-18) | `ACN_CtrLoRALoader` | 2 / 0 | `CONTROL_NET` |

<a name="group-5"></a>

### Adv-ControlNet 🛂🅐🅒🅝/Reference

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Reference ControlNet (Finetune) 🛂🅐🅒🅝](ports-02.md#node-19) | `ACN_ReferenceControlNetFinetune` | 6 / 0 | `CONTROL_NET` |
| [Reference ControlNet 🛂🅐🅒🅝](ports-02.md#node-20) | `ACN_ReferenceControlNet` | 3 / 0 | `CONTROL_NET` |

<a name="group-6"></a>

### Adv-ControlNet 🛂🅐🅒🅝/Reference/preprocess

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Reference Preproccessor 🛂🅐🅒🅝](ports-03.md#node-21) | `ACN_ReferencePreprocessor` | 3 / 0 | `IMAGE` |

<a name="group-7"></a>

### Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load SparseCtrl Model 🛂🅐🅒🅝](ports-03.md#node-22) | `ACN_SparseCtrlLoaderAdvanced` | 4 / 6 | `CONTROL_NET` |
| [SparseCtrl Index Method 🛂🅐🅒🅝](ports-03.md#node-23) | `ACN_SparseCtrlIndexMethodNode` | 1 / 0 | `SPARSE_METHOD` |
| [SparseCtrl Spread Method 🛂🅐🅒🅝](ports-03.md#node-24) | `ACN_SparseCtrlSpreadMethodNode` | 1 / 0 | `SPARSE_METHOD` |

<a name="group-8"></a>

### Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/experimental

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝](ports-03.md#node-25) | `ACN_SparseCtrlMergedLoaderAdvanced` | 5 / 2 | `CONTROL_NET` |

<a name="group-9"></a>

### Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/extras

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SparseCtrl Weight Extras 🛂🅐🅒🅝](ports-03.md#node-26) | `ACN_SparseCtrlWeightExtras` | 0 / 4 | `CN_WEIGHTS_EXTRAS` |

<a name="group-10"></a>

### Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/preprocess

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [RGB SparseCtrl 🛂🅐🅒🅝](ports-03.md#node-27) | `ACN_SparseCtrlRGBPreprocessor` | 3 / 0 | `IMAGE` |

<a name="group-11"></a>

### Adv-ControlNet 🛂🅐🅒🅝/keyframes

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Latent Keyframe From List 🛂🅐🅒🅝](ports-03.md#node-28) | `LatentKeyframeBatchedGroup` | 1 / 2 | `LATENT_KEYFRAME` |
| [Latent Keyframe Group 🛂🅐🅒🅝](ports-03.md#node-29) | `LatentKeyframeGroup` | 1 / 3 | `LATENT_KEYFRAME` |
| [Latent Keyframe Interp. 🛂🅐🅒🅝](ports-03.md#node-30) | `LatentKeyframeTiming` | 5 / 2 | `LATENT_KEYFRAME` |
| [Latent Keyframe 🛂🅐🅒🅝](ports-04.md#node-31) | `LatentKeyframe` | 2 / 1 | `LATENT_KEYFRAME` |
| [Timestep Keyframe From List 🛂🅐🅒🅝](ports-04.md#node-32) | `ACN_TimestepKeyframeFromStrengthList` | 3 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe Interp. 🛂🅐🅒🅝](ports-04.md#node-33) | `ACN_TimestepKeyframeInterpolation` | 6 / 7 | `TIMESTEP_KEYFRAME` |
| [Timestep Keyframe 🛂🅐🅒🅝](ports-04.md#node-34) | `TimestepKeyframe` | 1 / 8 | `TIMESTEP_KEYFRAME` |

<a name="group-12"></a>

### Adv-ControlNet 🛂🅐🅒🅝/loaders

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Anima LLLite Model 🛂🅐🅒🅝](ports-04.md#node-35) | `ACN_AnimaLLLiteLoaderAdvanced` | 1 / 1 | `CONTROL_NET` |

<a name="group-13"></a>

### Adv-ControlNet 🛂🅐🅒🅝/weights

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Default Weights 🛂🅐🅒🅝](ports-04.md#node-36) | `ACN_DefaultUniversalWeights` | 0 / 1 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Masked Weights 🛂🅐🅒🅝](ports-04.md#node-37) | `ScaledSoftMaskedUniversalWeights` | 3 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Scaled Soft Weights 🛂🅐🅒🅝](ports-04.md#node-38) | `ACN_ScaledSoftControlNetWeights` | 1 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |

<a name="group-14"></a>

### Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ControlNet Custom Weights \[Anima\] 🛂🅐🅒🅝](ports-04.md#node-39) | `ACN_CustomControlNetWeightsAnima` | 28 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[Flux\] 🛂🅐🅒🅝](ports-04.md#node-40) | `ACN_CustomControlNetWeightsFlux` | 19 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝](ports-05.md#node-41) | `ACN_CustomControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝](ports-05.md#node-42) | `ACN_SoftControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |

<a name="group-15"></a>

### Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](ports-05.md#node-43) | `ACN_CustomT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](ports-05.md#node-44) | `ACN_SoftT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |

<a name="group-16"></a>

### Adv-ControlNet 🛂🅐🅒🅝/weights/extras

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Anima LLLite Extras 🛂🅐🅒🅝](ports-05.md#node-45) | `ACN_AnimaLLLiteExtras` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |
| [Middle Weight Extras 🛂🅐🅒🅝](ports-05.md#node-46) | `ACN_ExtrasMiddleMult` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |
