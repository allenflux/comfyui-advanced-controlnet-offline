# ComfyUI-Advanced-ControlNet · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `LatentKeyframe`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Latent Keyframe"]
    A["batch_index · INT<br/>strength · FLOAT"] -->|必填| N
    B["prev_latent_kf · LATENT_KEYFRAME"] -->|可选| N
    N -->|输出| Z["LATENT_KF · LATENT_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_index` | `INT` | 整数 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| 输出 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-32"></a>

### Timestep Keyframe From List 🛂🅐🅒🅝

工作流标识 `ACN_TimestepKeyframeFromStrengthList`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Timestep Keyframe From List"]
    A["float_strengths · FLOAT<br/>start_percent · FLOAT<br/>end_percent · FLOAT"] -->|必填| N
    B["prev_timestep_kf · TIMESTEP_KEYFRAME<br/>cn_weights · CONTROL_NET_WEIGHTS<br/>latent_keyframe · LATENT_KEYFRAME<br/>null_latent_kf_strength · FLOAT<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["TIMESTEP_KF · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float_strengths` | `FLOAT` | 接线输入 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| 可选 | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| 可选 | `null_latent_kf_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `inherit_missing` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 可选 | `print_keyframes` | `BOOLEAN` | 布尔值 |
| 输出 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-33"></a>

### Timestep Keyframe Interp. 🛂🅐🅒🅝

工作流标识 `ACN_TimestepKeyframeInterpolation`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Timestep Keyframe Interp."]
    A["start_percent · FLOAT<br/>end_percent · FLOAT<br/>strength_start · FLOAT<br/>strength_end · FLOAT<br/>另有 2 项"] -->|必填| N
    B["prev_timestep_kf · TIMESTEP_KEYFRAME<br/>cn_weights · CONTROL_NET_WEIGHTS<br/>latent_keyframe · LATENT_KEYFRAME<br/>null_latent_kf_strength · FLOAT<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["TIMESTEP_KF · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `strength_start` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `strength_end` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `interpolation` | `COMBO` | 下拉选项 |
| 必填 | `intervals` | `INT` | 2 ～ 100 |
| 可选 | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| 可选 | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| 可选 | `null_latent_kf_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `inherit_missing` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 可选 | `print_keyframes` | `BOOLEAN` | 布尔值 |
| 输出 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-34"></a>

### Timestep Keyframe 🛂🅐🅒🅝

工作流标识 `TimestepKeyframe`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Timestep Keyframe"]
    A["start_percent · FLOAT"] -->|必填| N
    B["prev_timestep_kf · TIMESTEP_KEYFRAME<br/>strength · FLOAT<br/>cn_weights · CONTROL_NET_WEIGHTS<br/>latent_keyframe · LATENT_KEYFRAME<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["TIMESTEP_KF · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `prev_timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `cn_weights` | `CONTROL_NET_WEIGHTS` | — |
| 可选 | `latent_keyframe` | `LATENT_KEYFRAME` | — |
| 可选 | `null_latent_kf_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `inherit_missing` | `BOOLEAN` | 布尔值 |
| 可选 | `guarantee_steps` | `INT` | 整数 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 输出 1 | `TIMESTEP_KF` | `TIMESTEP_KEYFRAME` | — |

<a name="node-35"></a>

### Load Anima LLLite Model 🛂🅐🅒🅝

工作流标识 `ACN_AnimaLLLiteLoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/loaders`

```mermaid
flowchart LR
    N["Load Anima LLLite Model"]
    A["model_patch · COMBO"] -->|必填| N
    B["timestep_kf · TIMESTEP_KEYFRAME"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_patch` | `COMBO` | 下拉选项 |
| 可选 | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-36"></a>

### Default Weights 🛂🅐🅒🅝

工作流标识 `ACN_DefaultUniversalWeights`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights`

```mermaid
flowchart LR
    N["Default Weights"]
    B["cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-37"></a>

### Scaled Soft Masked Weights 🛂🅐🅒🅝

工作流标识 `ScaledSoftMaskedUniversalWeights`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights`

```mermaid
flowchart LR
    N["Scaled Soft Masked Weights"]
    A["mask · MASK<br/>min_base_multiplier · FLOAT<br/>max_base_multiplier · FLOAT"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `min_base_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max_base_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-38"></a>

### Scaled Soft Weights 🛂🅐🅒🅝

工作流标识 `ACN_ScaledSoftControlNetWeights`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights`

```mermaid
flowchart LR
    N["Scaled Soft Weights"]
    A["base_multiplier · FLOAT"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-39"></a>

### ControlNet Custom Weights \[Anima\] 🛂🅐🅒🅝

工作流标识 `ACN_CustomControlNetWeightsAnima`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

```mermaid
flowchart LR
    N["ControlNet Custom Weights  Anima"]
    A["block_0 · FLOAT<br/>block_1 · FLOAT<br/>block_2 · FLOAT<br/>block_3 · FLOAT<br/>另有 24 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `block_0` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_1` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_2` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_3` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_4` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_5` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_6` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_7` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_8` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_9` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_12` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_13` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_14` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_15` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_16` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_17` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_18` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_19` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_20` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_21` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_22` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_23` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_24` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_25` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_26` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `block_27` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-40"></a>

### ControlNet Custom Weights \[Flux\] 🛂🅐🅒🅝

工作流标识 `ACN_CustomControlNetWeightsFlux`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

```mermaid
flowchart LR
    N["ControlNet Custom Weights  Flux"]
    A["input_0 · FLOAT<br/>input_1 · FLOAT<br/>input_2 · FLOAT<br/>input_3 · FLOAT<br/>另有 15 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_0` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_1` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_2` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_3` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_4` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_5` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_6` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_7` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_8` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_9` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_12` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_13` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_14` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_15` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_16` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_17` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `input_18` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
