# ComfyUI-Advanced-ControlNet · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ACN_ReferencePreprocessor`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/Reference/preprocess`

```mermaid
flowchart LR
    N["Reference Preproccessor"]
    A["image · IMAGE<br/>vae · VAE<br/>latent_size · LATENT"] -->|必填| N
    N -->|输出| Z["proc_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent_size` | `LATENT` | 潜空间样本 |
| 输出 1 | `proc_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-22"></a>

### Load SparseCtrl Model 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlLoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

```mermaid
flowchart LR
    N["Load SparseCtrl Model"]
    A["sparsectrl_name · COMBO<br/>use_motion · BOOLEAN<br/>motion_strength · FLOAT<br/>motion_scale · FLOAT"] -->|必填| N
    B["sparse_method · SPARSE_METHOD<br/>tk_optional · TIMESTEP_KEYFRAME<br/>context_aware · COMBO<br/>sparse_hint_mult · FLOAT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sparsectrl_name` | `COMBO` | 下拉选项 |
| 必填 | `use_motion` | `BOOLEAN` | 布尔值 |
| 必填 | `motion_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `motion_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_method` | `SPARSE_METHOD` | — |
| 可选 | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| 可选 | `context_aware` | `COMBO` | 下拉选项 |
| 可选 | `sparse_hint_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_nonhint_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_mask_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-23"></a>

### SparseCtrl Index Method 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlIndexMethodNode`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

```mermaid
flowchart LR
    N["SparseCtrl Index Method"]
    A["indexes · STRING"] -->|必填| N
    N -->|输出| Z["SPARSE_METHOD"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `indexes` | `STRING` | 文本 |
| 输出 1 | `SPARSE_METHOD` | `SPARSE_METHOD` | — |

<a name="node-24"></a>

### SparseCtrl Spread Method 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlSpreadMethodNode`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl`

```mermaid
flowchart LR
    N["SparseCtrl Spread Method"]
    A["spread · COMBO"] -->|必填| N
    N -->|输出| Z["SPARSE_METHOD"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `spread` | `COMBO` | 下拉选项 |
| 输出 1 | `SPARSE_METHOD` | `SPARSE_METHOD` | — |

<a name="node-25"></a>

### 🧪Load Merged SparseCtrl Model 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlMergedLoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/experimental`

```mermaid
flowchart LR
    N["Load Merged SparseCtrl Model"]
    A["sparsectrl_name · COMBO<br/>control_net_name · COMBO<br/>use_motion · BOOLEAN<br/>motion_strength · FLOAT<br/>另有 1 项"] -->|必填| N
    B["sparse_method · SPARSE_METHOD<br/>tk_optional · TIMESTEP_KEYFRAME"] -->|可选| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sparsectrl_name` | `COMBO` | 下拉选项 |
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `use_motion` | `BOOLEAN` | 布尔值 |
| 必填 | `motion_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `motion_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_method` | `SPARSE_METHOD` | — |
| 可选 | `tk_optional` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-26"></a>

### SparseCtrl Weight Extras 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlWeightExtras`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/extras`

```mermaid
flowchart LR
    N["SparseCtrl Weight Extras"]
    B["cn_extras · CN_WEIGHTS_EXTRAS<br/>sparse_hint_mult · FLOAT<br/>sparse_nonhint_mult · FLOAT<br/>sparse_mask_mult · FLOAT"] -->|可选| N
    N -->|输出| Z["cn_extras · CN_WEIGHTS_EXTRAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |
| 可选 | `sparse_hint_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_nonhint_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `sparse_mask_mult` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `cn_extras` | `CN_WEIGHTS_EXTRAS` | — |

<a name="node-27"></a>

### RGB SparseCtrl 🛂🅐🅒🅝

工作流标识 `ACN_SparseCtrlRGBPreprocessor`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/SparseCtrl/preprocess`

```mermaid
flowchart LR
    N["RGB SparseCtrl"]
    A["image · IMAGE<br/>vae · VAE<br/>latent_size · LATENT"] -->|必填| N
    N -->|输出| Z["proc_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent_size` | `LATENT` | 潜空间样本 |
| 输出 1 | `proc_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-28"></a>

### Latent Keyframe From List 🛂🅐🅒🅝

工作流标识 `LatentKeyframeBatchedGroup`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Latent Keyframe From List"]
    A["float_strengths · FLOAT"] -->|必填| N
    B["prev_latent_kf · LATENT_KEYFRAME<br/>print_keyframes · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT_KF · LATENT_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float_strengths` | `FLOAT` | 接线输入 |
| 可选 | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| 可选 | `print_keyframes` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-29"></a>

### Latent Keyframe Group 🛂🅐🅒🅝

工作流标识 `LatentKeyframeGroup`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Latent Keyframe Group"]
    A["index_strengths · STRING"] -->|必填| N
    B["prev_latent_kf · LATENT_KEYFRAME<br/>latent_optional · LATENT<br/>print_keyframes · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT_KF · LATENT_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index_strengths` | `STRING` | 文本 |
| 可选 | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| 可选 | `latent_optional` | `LATENT` | 潜空间样本 |
| 可选 | `print_keyframes` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

<a name="node-30"></a>

### Latent Keyframe Interp. 🛂🅐🅒🅝

工作流标识 `LatentKeyframeTiming`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/keyframes`

```mermaid
flowchart LR
    N["Latent Keyframe Interp."]
    A["batch_index_from · INT<br/>batch_index_to_excl · INT<br/>strength_from · FLOAT<br/>strength_to · FLOAT<br/>另有 1 项"] -->|必填| N
    B["prev_latent_kf · LATENT_KEYFRAME<br/>print_keyframes · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT_KF · LATENT_KEYFRAME"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_index_from` | `INT` | 整数 |
| 必填 | `batch_index_to_excl` | `INT` | 整数 |
| 必填 | `strength_from` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `strength_to` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `interpolation` | `COMBO` | 下拉选项 |
| 可选 | `prev_latent_kf` | `LATENT_KEYFRAME` | — |
| 可选 | `print_keyframes` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT_KF` | `LATENT_KEYFRAME` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
