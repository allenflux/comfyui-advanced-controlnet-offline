# Advanced ControlNet · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ACN_AdvancedControlNetApply_v2`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝`

![Apply Advanced ControlNet 🛂🅐🅒🅝 · 接线图](art/node-011.svg)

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
| 可选 | `vae_optional` | `VAE` | 图像编解码器 |
| 可选 | `inpaint_mask` | `MASK` | 遮罩 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-12"></a>

### Apply Advanced ControlNet(1) 🛂🅐🅒🅝

工作流标识 `ACN_AdvancedControlNetApplySingle_v2`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝`

![Apply Advanced ControlNet(1) 🛂🅐🅒🅝 · 接线图](art/node-012.svg)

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
| 可选 | `vae_optional` | `VAE` | 图像编解码器 |
| 可选 | `inpaint_mask` | `MASK` | 遮罩 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `model_opt` | `MODEL` | 扩散模型 |

<a name="node-13"></a>

### Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝

工作流标识 `ACN_DiffControlNetLoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝`

![Load Advanced ControlNet Model (diff) 🛂🅐🅒🅝 · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `cnet` | `COMBO` | 下拉选项 |
| 可选 | `_tk_opt` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-14"></a>

### Load Advanced ControlNet Model 🛂🅐🅒🅝

工作流标识 `ACN_ControlNetLoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝`

![Load Advanced ControlNet Model 🛂🅐🅒🅝 · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cnet` | `COMBO` | 下拉选项 |
| 可选 | `_tk_opt` | `TIMESTEP_KEYFRAME` | — |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-15"></a>

### ControlNet++ Input 🛂🅐🅒🅝

工作流标识 `ACN_ControlNet++InputNode`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![ControlNet++ Input 🛂🅐🅒🅝 · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `control_type` | `COMBO` | 下拉选项 |
| 可选 | `prev_plus_input` | `PLUS_INPUT` | — |
| 输出 1 | `PLUS_INPUT` | `PLUS_INPUT` | — |

<a name="node-16"></a>

### Load ControlNet++ Model (Multi) 🛂🅐🅒🅝

工作流标识 `ACN_ControlNet++LoaderAdvanced`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![Load ControlNet++ Model (Multi) 🛂🅐🅒🅝 · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `plus_input` | `PLUS_INPUT` | — |
| 必填 | `name` | `COMBO` | 下拉选项 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |
| 输出 2 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-17"></a>

### Load ControlNet++ Model (Single) 🛂🅐🅒🅝

工作流标识 `ACN_ControlNet++LoaderSingle`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/ControlNet++`

![Load ControlNet++ Model (Single) 🛂🅐🅒🅝 · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `name` | `COMBO` | 下拉选项 |
| 必填 | `control_type` | `COMBO` | 下拉选项 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-18"></a>

### Load CtrLoRA Model 🛂🅐🅒🅝

工作流标识 `ACN_CtrLoRALoader`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/CtrLoRA`

![Load CtrLoRA Model 🛂🅐🅒🅝 · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base` | `COMBO` | 下拉选项 |
| 必填 | `lora` | `COMBO` | 下拉选项 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-19"></a>

### Reference ControlNet (Finetune) 🛂🅐🅒🅝

工作流标识 `ACN_ReferenceControlNetFinetune`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/Reference`

![Reference ControlNet (Finetune) 🛂🅐🅒🅝 · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `attn_style_fidelity` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `attn_ref_weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `attn_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `adain_style_fidelity` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `adain_ref_weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `adain_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-20"></a>

### Reference ControlNet 🛂🅐🅒🅝

工作流标识 `ACN_ReferenceControlNet`　·　菜单 `Adv-ControlNet 🛂🅐🅒🅝/Reference`

![Reference ControlNet 🛂🅐🅒🅝 · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `reference_type` | `COMBO` | 下拉选项 |
| 必填 | `style_fidelity` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ref_weight` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
