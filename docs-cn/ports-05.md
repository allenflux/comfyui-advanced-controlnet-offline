# ComfyUI-Advanced-ControlNet · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝](#node-41) | `ACN_CustomControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝](#node-42) | `ACN_SoftControlNetWeightsSD15` | 13 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Custom Weights 🛂🅐🅒🅝](#node-43) | `ACN_CustomT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [T2IAdapter Soft Weights 🛂🅐🅒🅝](#node-44) | `ACN_SoftT2IAdapterWeights` | 4 / 2 | `CONTROL_NET_WEIGHTS` · `TIMESTEP_KEYFRAME` |
| [Anima LLLite Extras 🛂🅐🅒🅝](#node-45) | `ACN_AnimaLLLiteExtras` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |
| [Middle Weight Extras 🛂🅐🅒🅝](#node-46) | `ACN_ExtrasMiddleMult` | 1 / 1 | `CN_WEIGHTS_EXTRAS` |

<a name="node-41"></a>

### ControlNet Custom Weights \[SD1.5\] 🛂🅐🅒🅝

工作流标识 `ACN_CustomControlNetWeightsSD15`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

```mermaid
flowchart LR
    N["ControlNet Custom Weights  SD1.5"]
    A["output_0 · FLOAT<br/>output_1 · FLOAT<br/>output_2 · FLOAT<br/>output_3 · FLOAT<br/>另有 9 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `output_0` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_1` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_2` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_3` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_4` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_5` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_6` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_7` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_8` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_9` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `middle_0` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-42"></a>

### ControlNet Soft Weights \[SD1.5\] 🛂🅐🅒🅝

工作流标识 `ACN_SoftControlNetWeightsSD15`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/ControlNet`

```mermaid
flowchart LR
    N["ControlNet Soft Weights  SD1.5"]
    A["output_0 · FLOAT<br/>output_1 · FLOAT<br/>output_2 · FLOAT<br/>output_3 · FLOAT<br/>另有 9 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `output_0` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_1` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_2` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_3` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_4` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_5` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_6` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_7` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_8` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_9` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `output_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `middle_0` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-43"></a>

### T2IAdapter Custom Weights 🛂🅐🅒🅝

工作流标识 `ACN_CustomT2IAdapterWeights`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter`

```mermaid
flowchart LR
    N["T2IAdapter Custom Weights"]
    A["input_0 · FLOAT<br/>input_1 · FLOAT<br/>input_2 · FLOAT<br/>input_3 · FLOAT"] -->|必填| N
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
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-44"></a>

### T2IAdapter Soft Weights 🛂🅐🅒🅝

工作流标识 `ACN_SoftT2IAdapterWeights`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/T2IAdapter`

```mermaid
flowchart LR
    N["T2IAdapter Soft Weights"]
    A["input_0 · FLOAT<br/>input_1 · FLOAT<br/>input_2 · FLOAT<br/>input_3 · FLOAT"] -->|必填| N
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
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-45"></a>

### Anima LLLite Extras 🛂🅐🅒🅝

工作流标识 `ACN_AnimaLLLiteExtras`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/extras`

```mermaid
flowchart LR
    N["Anima LLLite Extras"]
    A["inpaint_mask · MASK"] -->|必填| N
    B["cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["cn_extras · CN_WEIGHTS_EXTRAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inpaint_mask` | `MASK` | 遮罩 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

<a name="node-46"></a>

### Middle Weight Extras 🛂🅐🅒🅝

工作流标识 `ACN_ExtrasMiddleMult`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/weights/extras`

```mermaid
flowchart LR
    N["Middle Weight Extras"]
    A["middle_mult · FLOAT"] -->|必填| N
    B["cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["cn_extras · CN_WEIGHTS_EXTRAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `middle_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)
