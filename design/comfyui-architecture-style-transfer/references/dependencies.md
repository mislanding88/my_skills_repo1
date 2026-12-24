# CF 致敬系列模型与节点清单

模型需从[原夸克分享](https://pan.quark.cn/s/1296c943dfb0)按需另行下载。分享说明标为永久有效、无提取码。进入 `CF致敬系列/` 查第三至六期备用模型。第六期含建筑和通用风格迁移两款 Qwen-Image-Edit-2511-FP8 LoRA，各约 1.2 GB。自用整合包的 `models/` 含 64 个分类文件夹，另有 31.2 GB 的 `自用包20260509.zip`，单个工作流可按下表取件。

目录相对 `ComfyUI/models/`，保留加载器中的子路径。旧安装可按节点映射使用 `unet` 或 `clip`。SeedVR2 和 llama.cpp 以插件注册的搜索目录为准。节点按导出记录分组，缺少包名的按节点名查找。旁路或未接线的节点可能仍触发缺失提示。清单按加载器选值统计，含备用和关闭项，不含预处理器隐式权重及过期下载元数据。

9 个工作流按图内去重共 45 项，跨图去重共 30 个模型文件。

## 01 精模转写实

[打开工作流](../workflows/01-fine-style-transfer.json)

在 #63 放精模图。#19 要求补充周边环境、生成写实效果图。可加“保留开窗分格与檐口高度”。另外两路图默认旁路。

最长边 1280，6 步，CFG 1，Euler / simple。转真实 LoRA 强度 0.9。两个 GGUF 加载器均未连线，切换时同步检查模型与编码器。

- `vae` — `flux2-vae.safetensors`
- `text_encoders` — `qwen3-8b-abliterated-q5_k_m.gguf`、`qwen_3_8b_fp8mixed.safetensors`
- `diffusion_models` — `flux-2-klein\flux-2-klein-9b-Q4_K_M.gguf`、`flux-2-klein\flux-2-klein-9b-fp8.safetensors`
- `loras` — `flux-2-klein\Klein_9B-anything2real_a_patched.safetensors`

**自定义节点**

- comfyui_memory_cleanup — `RAMCleanup`
- comfyui-easy-use — `easy cleanGpuUsed`
- ComfyUI-GGUF — `CLIPLoaderGGUF`、`UnetLoaderGGUF`
- 按节点名查找 — `Fast Groups Bypasser (rgthree)`、`EasySizeSimpleImage`

## 02 粗模立面迁移

[打开工作流](../workflows/02-coarse-qwen-style-transfer.json)

原图 #46 决定体量，参考图 #47 提供立面和环境。#1 要求将图 1 变成参考图 2 的真实照片，#23 排除过曝、模糊、文字和标志。#53 的加强复刻文本已旁路，改词时检查 #1 的 prompt 输入。

8 步，CFG 2.5，euler_ancestral / beta。深度控制强度 0.2，作用于前 20%，线稿分支旁路。DepthAnythingV2Preprocessor 可能另需预处理权重，JSON 未指定文件。

- `vae` — `qwen_image_vae.safetensors`
- `text_encoders` — `qwen_2.5_vl_7b_fp8_scaled.safetensors`
- `controlnet` — `Qwen-Image-InstantX-ControlNet-Union.safetensors`
- `loras` — `consistence_edit_v2.safetensors`
- `diffusion_models` — `svdq-int4_r128-qwen-image-edit-2509-lightningv2.0-4steps.safetensors`

**自定义节点**

- ComfyUI-nunchaku — `NunchakuQwenImageDiTLoader`
- comfyui_layerstyle — `LayerUtility: ImageReel`、`LayerUtility: ImageReelComposit`
- comfyui-easy-use — `easy cleanGpuUsed`
- comfyui_controlnet_aux — `AIO_Preprocessor`
- 按节点名查找 — `Fast Groups Bypasser (rgthree)`
- cg-use-everywhere — `Anything Everywhere`
- pr-was-node-suite-comfyui-47064894 — `Text Multiline`

## 03 LoRA 对照

[打开工作流](../workflows/03-style-transfer-lora.json)

#403 放原图，#404 放参考图。修改 #410，同时驱动两路编码器，要求补充周边并迁移图 2 画风。编码器中替换瓶子的旧文本未生效。

两路均为 4 步、CFG 1、Euler。#408 强度 0.4，比较立面与环境变化。其 properties.models 遗留的 Qwen-Image-Lightning-8steps-V1.0.safetensors 并非加载选项，不计入依赖。

- `vae` — `flux2-vae.safetensors`
- `text_encoders` — `qwen_3_8b_fp8mixed.safetensors`
- `diffusion_models` — `flux-2-klein\flux-2-klein-9b-fp8.safetensors`
- `loras` — `Klein-万物迁移.safetensors`

**自定义节点**

- comfyui_layerstyle — `LayerUtility: ImageReelComposit`、`LayerUtility: ImageReel`
- ComfyUI_Comfyroll_CustomNodes — `CR Text`
- rgthree-comfy — `Image Comparer (rgthree)`

## 004 Klein 升级版

[打开工作流](../workflows/004-flux-klein-upgraded.json)

#125 放结构图。#189 已旁路且未连接，仅换参考图不会改风格。直接改 #346 的视角、构图、材质和光照，删掉示例塔楼描述。#347 排除过曝、模糊等。

4 步，CFG 1，Euler，固定种子。画布保留反推分组名，当前直接编码文本，无需视觉语言模型。

- `diffusion_models` — `new_flux-2-klein-9b.safetensors`
- `vae` — `flux2-vae.safetensors`
- `text_encoders` — `qwen_3_8b.safetensors`

**自定义节点**

- comfyui_layerstyle — `LayerUtility: ImageReel`
- comfyui-easy-use — `easy imageSize`、`easy positive`、`easy seed`、`easy clearCacheAll`、`easy cleanGpuUsed`
- kijai/ComfyUI-KJNodes — `SetNode`
- rgthree-comfy — `Image Comparer (rgthree)`

## 04 Qwen3.5 反推版

[打开工作流](../workflows/04-klein-3.5-reverse.json)

#125 放结构图，#189 放风格图。#357 只分析镜头与构图，#352 提取材质、立面、光线和环境。检查拼接结果，保留图 1 构图，采用图 2 风格，删除误识别文字。

4 步，CFG 1，Euler，默认随机种子。两个反推加载器共用同一对 GGUF，须同时选语言模型和视觉投影。显存不足可改用 004 手写描述。

- `diffusion_models` — `flux-2-klein\flux-2-klein-9b-fp8.safetensors`
- `text_encoders` — `qwen_3_8b_fp8mixed.safetensors`
- `vae` — `flux2-vae.safetensors`
- `llama.cpp 插件目录` — `Qwen-VL\Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-Q4_K_M.gguf`、`Qwen-VL\mmproj-Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-BF16.gguf`

**自定义节点**

- ComfyUI-KJNodes — `SetNode`、`GetNode`
- pr-was-node-suite-comfyui-47064894 — `Text List to Text`、`Text List`
- comfyui-easy-use — `easy positive`、`easy seed`、`easy imageSize`、`easy negative`、`easy stylesSelector`、`easy clearCacheAll`、`easy cleanGpuUsed`
- reservedvram — `ReservedVRAMSetter`
- comfyui_layerstyle — `LayerUtility: ImageReel`
- comfyui-custom-scripts — `ShowText|pysssss`
- llama-cpp_vllm — `llama_cpp_parameters`、`llama_cpp_instruct_adv`、`llama_cpp_model_loader`

## 05 360° 全景

[打开工作流](../workflows/05-panorama.json)

#129 放原图。#124 指定等矩形投影和保留原有美学，分块放大后由 #132 消除中间接缝和白条，并要求其余区域不变。

两次采样均为 4 步、CFG 1、Euler / simple。TTP 为 3×3、重叠 15%，SeedVR2 分辨率 2160。检查 2:1 比例、左右环接和天顶地面。

- `SEEDVR2` — `ema_vae_fp16.safetensors`、`seedvr2_ema_7b-Q4_K_M.gguf`
- `diffusion_models` — `qwen_image_edit_2511_bf16.safetensors`
- `loras` — `Qwen\Qwen-Image-Edit-2511-Lightning-4steps-V1.0-fp32.safetensors`、`251018_MICKMUMPITZ_QWEN-EDIT_360_03.safetensors`
- `vae` — `qwen_image_vae.safetensors`
- `text_encoders` — `qwen_2.5_vl_7b_fp8_scaled.safetensors`

**自定义节点**

- seedvr2_videoupscaler — `SeedVR2LoadVAEModel`、`SeedVR2VideoUpscaler`、`SeedVR2LoadDiTModel`
- 按节点名查找 — `TTP_Tile_image_size`、`TTP_Image_Tile_Batch`、`TTP_Image_Assy`
- comfyui_essentials — `SimpleComparison+`
- comfyui-easy-use — `easy imageListToImageBatch`、`easy imageBatchToImageList`
- rgthree-comfy — `Image Comparer (rgthree)`
- comfyui_layerstyle — `LayerUtility: If `
- comfyui-kjnodes — `GrowMaskWithBlur`、`CreateShapeMask`
- aining2022/ComfyUI_Swwan — `ImageResizeKJv2`、`LayerUtility: ImageScaleByAspectRatio V2`、`ImageConcanate`

## 07 SeedVR2 放大

[打开工作流](../workflows/07-seedvr2-upscale.json)

#12 放成图，无文本提示。对照原图检查窗框、栏杆、标识和纹理。生成式放大可能补出不存在的细节。

分辨率 2880，批量 1，VAE 分块 1024、重叠 128。缩小处理默认旁路。此处用 sharp 版，区别于 05。

- `SEEDVR2` — `ema_vae_fp16.safetensors`、`seedvr2_ema_7b_sharp-Q4_K_M.gguf`

**自定义节点**

- seedvr2_videoupscaler — `SeedVR2LoadVAEModel`、`SeedVR2VideoUpscaler`、`SeedVR2LoadDiTModel`
- 按节点名查找 — `Fast Groups Bypasser (rgthree)`
- rgthree-comfy — `Image Comparer (rgthree)`

## 08 多角度转换

[打开工作流](../workflows/08-flux2-klein-multi-angle.json)

#63 放原图。#139 设方位、仰俯和距离，#114 可补充“保持立面材料、楼层数和周围建筑不变”，通过拼接节点送入 #19。

相机初值 160、49、3.7。最长边 1280，6 步，CFG 1，Euler / simple，ColorMatch 强度 0.4。两项 GGUF 为未连线备用。

- `text_encoders` — `qwen3-8b-abliterated-q5_k_m.gguf`、`qwen_3_8b_fp8mixed.safetensors`
- `diffusion_models` — `flux-2-klein\flux-2-klein-9b-Q4_K_M.gguf`、`flux-2-klein\flux-2-klein-9b-fp8.safetensors`
- `vae` — `flux2-vae.safetensors`

**自定义节点**

- ComfyUI-GGUF — `CLIPLoaderGGUF`、`UnetLoaderGGUF`
- ComfyUI_Comfyroll_CustomNodes — `CR Text Concatenate`、`CR Prompt Text`
- 按节点名查找 — `EasySizeSimpleImage`
- comfyui-qwenmultiangle — `QwenMultiangleCameraNode`
- comfyui-easy-use — `easy cleanGpuUsed`
- comfyui-kjnodes — `ColorMatch`
- comfyui_memory_cleanup — `RAMCleanup`

## 09 建筑动画

[打开工作流](../workflows/09-architecture-animation.json)

按镜头顺序替换 #301 的四张示例图。在 #294 改全局描述和各段的建筑、环境、运镜，移除示例民宿、人物及配乐要求。负向排除字幕、水印和模糊。

示例 848×480、15 秒、24 fps。先运行“获取总帧数”，按秒数 × 帧率 + 1 得 361，填入 max_frames。将 #401 的关键帧与分段对齐，原图保存值为 0、120、240、350，改时核对尾帧。8 步，CFG 1，euler_ancestral / linear_quadratic。#407、#409 强度为 0.8、1。#406 未接线，talking-head 关闭。SageAttention 加速可选。

- `text_encoders` — `gemma-3-12b-it-heretic-Q4_K_M.gguf`、`ltx-2.3_text_projection_bf16.safetensors`
- `vae` — `LTX23_video_vae_bf16.safetensors`、`LTX23_audio_vae_bf16.safetensors`
- `diffusion_models` — `LTX2.3\LTX-2.3-22B-distilled-1.1-Q4_K_M.gguf`
- `loras` — `LTX-2.3\Ltx2.3-Licon-VBVR-I2V-390K-R32.safetensors`、`LTX-2.3\ltx2.3-transition.safetensors`、`LTX-2.3\LTX-2.3-22b-AV-LoRA-talking-head-v1.safetensors`

**自定义节点**

- ComfyUI-GGUF — `DualCLIPLoaderGGUF`、`UnetLoaderGGUF`
- comfyui-kjnodes — `VAELoaderKJ`、`PathchSageAttentionKJ`、`LTXVChunkFeedForward`、`INTConstant`、`LTX2SamplingPreviewOverride`、`LTX2_NAG`、`VisualizeSigmasKJ`
- comfyui_essentials — `SimpleMath+`
- comfyui-easy-use — `easy showAnything`
- kijai/ComfyUI-PromptRelay — `PromptRelayEncodeTimeline`
- WhatDreamsCost-ComfyUI — `LTXSequencer`、`MultiImageLoader`
- rgthree-comfy — `Power Lora Loader (rgthree)`
