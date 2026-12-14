# ComfyUI-Advanced-ControlNet · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ACN_AdvancedControlNetApply`

```mermaid
flowchart LR
    N["Apply Advanced ControlNet"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>control_net · CONTROL_NET<br/>image · IMAGE<br/>另有 3 项"] -->|必填| N
    B["mask_optional · MASK<br/>timestep_kf · TIMESTEP_KEYFRAME<br/>latent_kf_override · LATENT_KEYFRAME<br/>weights_override · CONTROL_NET_WEIGHTS<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>model_opt · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 可选 | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `latent_kf_override` | `LATENT_KEYFRAME` | — |
| 可选 | `weights_override` | `CONTROL_NET_WEIGHTS` | — |
| 可选 | `model_optional` | `MODEL` | 扩散模型 |
| 可选 | `vae_optional` | `VAE` | 图像编解码器 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `model_opt` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Apply Advanced ControlNet(1) 🛂🅐🅒🅝

工作流标识 `ACN_AdvancedControlNetApplySingle`

```mermaid
flowchart LR
    N["Apply Advanced ControlNet(1)"]
    A["conditioning · CONDITIONING<br/>control_net · CONTROL_NET<br/>image · IMAGE<br/>strength · FLOAT<br/>另有 2 项"] -->|必填| N
    B["mask_optional · MASK<br/>timestep_kf · TIMESTEP_KEYFRAME<br/>latent_kf_override · LATENT_KEYFRAME<br/>weights_override · CONTROL_NET_WEIGHTS<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["CONDITIONING<br/>model_opt · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask_optional` | `MASK` | 遮罩 |
| 可选 | `timestep_kf` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `latent_kf_override` | `LATENT_KEYFRAME` | — |
| 可选 | `weights_override` | `CONTROL_NET_WEIGHTS` | — |
| 可选 | `model_optional` | `MODEL` | 扩散模型 |
| 可选 | `vae_optional` | `VAE` | 图像编解码器 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `model_opt` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### ControlNet Custom Weights 🛂🅐🅒🅝

工作流标识 `CustomControlNetWeights`

```mermaid
flowchart LR
    N["ControlNet Custom Weights"]
    A["weight_00 · FLOAT<br/>weight_01 · FLOAT<br/>weight_02 · FLOAT<br/>weight_03 · FLOAT<br/>另有 10 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weight_00` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_01` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_02` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_03` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_04` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_05` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_06` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_07` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_08` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_09` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_12` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flip_weights` | `BOOLEAN` | 布尔值 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-4"></a>

### ControlNet Soft Weights 🛂🅐🅒🅝

工作流标识 `SoftControlNetWeights`

```mermaid
flowchart LR
    N["ControlNet Soft Weights"]
    A["weight_00 · FLOAT<br/>weight_01 · FLOAT<br/>weight_02 · FLOAT<br/>weight_03 · FLOAT<br/>另有 10 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weight_00` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_01` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_02` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_03` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_04` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_05` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_06` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_07` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_08` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_09` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_10` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_11` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_12` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flip_weights` | `BOOLEAN` | 布尔值 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-5"></a>

### Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝

工作流标识 `DiffControlNetLoaderAdvanced`

```mermaid
flowchart LR
    N["Load Advanced ControlNet Model (diff)"]
    A["model · MODEL<br/>control_net_name · COMBO"] -->|必填| N
    B["tk_optional · TIMESTEP_KEYFRAME"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 可选 | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-6"></a>

### Load Advanced ControlNet Model 🛂🅐🅒🅝

工作流标识 `ControlNetLoaderAdvanced`

```mermaid
flowchart LR
    N["Load Advanced ControlNet Model"]
    A["control_net_name · COMBO"] -->|必填| N
    B["tk_optional · TIMESTEP_KEYFRAME"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 可选 | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-7"></a>

### Scaled Soft Weights 🛂🅐🅒🅝

工作流标识 `ScaledSoftControlNetWeights`

```mermaid
flowchart LR
    N["Scaled Soft Weights"]
    A["base_multiplier · FLOAT<br/>flip_weights · BOOLEAN"] -->|必填| N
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
| 必填 | `flip_weights` | `BOOLEAN` | 布尔值 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-8"></a>

### T2IAdapter Custom Weights 🛂🅐🅒🅝

工作流标识 `CustomT2IAdapterWeights`

```mermaid
flowchart LR
    N["T2IAdapter Custom Weights"]
    A["weight_00 · FLOAT<br/>weight_01 · FLOAT<br/>weight_02 · FLOAT<br/>weight_03 · FLOAT<br/>另有 1 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weight_00` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_01` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_02` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_03` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flip_weights` | `BOOLEAN` | 布尔值 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-9"></a>

### T2IAdapter Soft Weights 🛂🅐🅒🅝

工作流标识 `SoftT2IAdapterWeights`

```mermaid
flowchart LR
    N["T2IAdapter Soft Weights"]
    A["weight_00 · FLOAT<br/>weight_01 · FLOAT<br/>weight_02 · FLOAT<br/>weight_03 · FLOAT<br/>另有 1 项"] -->|必填| N
    B["uncond_multiplier · FLOAT<br/>cn_extras · CN_WEIGHTS_EXTRAS"] -->|可选| N
    N -->|输出| Z["CN_WEIGHTS · CONTROL_NET_WEIGHTS<br/>TK_SHORTCUT · TIMESTEP_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weight_00` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_01` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_02` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_03` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flip_weights` | `BOOLEAN` | 布尔值 |
| 可选 | `uncond_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 输出 1 | `CN_WEIGHTS` | `CONTROL_NET_WEIGHTS` | — |
| 输出 2 | `TK_SHORTCUT` | `TIMESTEP_KEYFRAME` | — |

<a name="node-10"></a>

### 🚫Load Images \[DEPRECATED\] 🛂🅐🅒🅝

工作流标识 `LoadImagesFromDirectory`

```mermaid
flowchart LR
    N["Load Images  DEPRECATED"]
    A["directory · STRING"] -->|必填| N
    B["image_load_cap · INT<br/>start_index · INT"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `directory` | `STRING` | 文本 |
| 可选 | `image_load_cap` | `INT` | 整数 |
| 可选 | `start_index` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `INT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
