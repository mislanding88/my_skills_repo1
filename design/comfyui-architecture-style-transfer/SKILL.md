---
name: comfyui-architecture-style-transfer
description: 使用 CF 致敬系列 ComfyUI 工作流做建筑效果图风格迁移、粗模或精模出图、LoRA 对照、Qwen3.5 反推、360° 全景、SeedVR2 高清放大、多角度转换和建筑动画。当需要选择工作流、配置模型与自定义节点、调整提示词或排查缺失依赖时使用。
---

# CF 致敬系列建筑工作流

先确认现有素材、必须保留的建筑特征和交付形式。给出推荐 JSON、选用理由、输入图顺序和首轮参数。按编号查[模型、插件与提示词清单](references/dependencies.md)，只准备所选路线需要的文件。

## 1. 按输入和目标选图

| 工作流 | 适用场景 | 首先调整 |
| --- | --- | --- |
| [01 精模](workflows/01-fine-style-transfer.json) | 门窗、构件已明确，用 Klein 9B 转写实并补环境 | 换主图，限定保留项，先保留默认单图模式 |
| [02 粗模 Qwen](workflows/02-coarse-qwen-style-transfer.json) | 只有体块和机位，用 Nunchaku Qwen Edit 2509 的深度控制保体量，从参考图借立面 | 图 1 放粗模，图 2 放目标立面，检查深度图轮廓 |
| [03 LoRA 对照](workflows/03-style-transfer-lora.json) | 同一对图比较 Klein 原模型与万物迁移 LoRA | 统一两路种子和分辨率，从强度 0.4 开始 |
| [004 Klein 升级版](workflows/004-flux-klein-upgraded.json) | 已能用文字描述设计，或希望省去视觉模型 | 用项目描述替换内置长提示词，参考图支路默认未接通 |
| [04 改 3.5 反推版](workflows/04-klein-3.5-reverse.json) | 有两张图，想分别提取构图和风格 | Qwen3.5 读图，Klein 负责生成，先检查两段反推文本 |
| [05 全景图](workflows/05-panorama.json) | 从单图扩展为 360° 全景 | Qwen Edit 2511 生成后分块放大，再修接缝 |
| [07 高清放大](workflows/07-seedvr2-upscale.json) | 已定稿，只需提高输出分辨率 | 用 SeedVR2 sharp，局部对比原图 |
| [08 多角度](workflows/08-flux2-klein-multi-angle.json) | 从单张效果图试探其他机位 | 小幅改变相机方位、俯仰与距离 |
| [09 建筑动画](workflows/09-architecture-animation.json) | 用一张或多张定稿图制作 LTX 2.3 运镜视频 | 先算总帧数，再对齐分段提示词和关键帧 |

保留两个 04 版本，系列文件没有 06。要从粗模交付高清多角度图，可先用 02 确认立面，再用 08 试机位，逐张核对后用 07 放大。新视角和全景的遮挡区域依赖生成推断，不能据此确认实际构造。

## 2. 导入与首轮出图

1. 把 JSON 拖入 ComfyUI 或通过工作流菜单打开，另存项目副本。记录缺失节点，按清单查找对应插件，装入 `custom_nodes/` 并按插件说明补环境依赖，重启后再检查。
2. 将主模型、编码器、VAE、LoRA、ControlNet 分别放入 `models/` 下的 `diffusion_models/`、`text_encoders/`、`vae/`、`loras/`、`controlnet/`。刷新模型列表，逐一重选本机路径。GGUF 备用加载器需要接线才能生效，切换时检查编码器与模型版本。
3. 重新上传项目图片，检查裁剪、长宽比和输入顺序。沿连线找到实际供词节点。可写“保持图 1 的轮廓、层数、开间和相机位置，按图 2 调整幕墙材料与绿化，阴天漫射光，写实建筑摄影”。单图时删除图 2 指令，明确材料和光照。
4. 首轮沿用该图的步数、CFG、采样器和调度器。固定种子、批量设为 1 做对照。先检查体量和透视，再调风格。若窗格漂移，先减小 LoRA 强度，02 可再逐步提高深度约束。每次只改一项。
5. 确认后再提高分辨率。显存不足先降长边或分块尺寸。检查输出节点、保存位置和成图，记录种子、模型版本与参数。仅检查过 JSON 时明确说明尚未推理验证。

## 3. 原指南与排错

以下摘自《致敬系列必看说明》（原件 `guide.docx`）的操作要点。教程期数与 JSON 编号不一一对应。缺文件时先分清模型与节点，按原作者视频简介或置顶评论核对版本。

- 第一期和第七期参考黑鹤001 的单图、多图编辑及视频教程。第二期未列补充文件。
- 第三期参考 RunningHub 设计爱好者。若 Nunchaku Qwen-Image DiT Loader 加载失败，核对 Python、PyTorch、CUDA 与安装轮子。作者从 1.0.0 换到 1.1.0 的案例仅供排错。第三期备用目录另有一致性 LoRA 和 ControlNet。
- 第四期按 wuli大雄oO 发布日期匹配万物迁移工作流和 LoRA。转真实 LoRA 与 Flux2-Klein-9B-True-v2 可查第四期备用目录，具体选值以当前加载器为准。
- 第五期参考 RunningHub HyLan_L 的单图转全景。第六期参考 fg-凡工的建筑迁移，改版用 Qwen3.5 反推，安装可参考黑鹤001。
