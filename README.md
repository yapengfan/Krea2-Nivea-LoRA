# Krea2-Nivea-LoRA

Nivea（妮薇娅）—— 基于 Krea 2 训练的银白龙娘角色 LoRA，供非商业性插画创作与交流使用。

妮薇娅的标志是银白长发、浅紫眼睛、白色分节龙角和带垂饰的银色结形头饰。三份 LoRA 都从 **Krea 2 Raw** 训练而来，可分别加载到兼容的 Krea 2 工作流中。初次使用建议从 **V9 2250 步、强度 1.0** 开始。

**下载前请先阅读并接受 [Krea 2 原始许可](LICENSE-KREA.txt) 和 [角色权重使用条款](TERMS.md)，并保留 [署名声明](NOTICE.txt)。** 本项目的角色授权范围为非商业插画创作与交流。

## 下载与选择

[打开 GitHub Releases 下载独立权重](https://github.com/yapengfan/Krea2-Nivea-LoRA/releases/tag/v1.0.0) · [SHA-256 校验清单](SHA256SUMS.txt)

挑选一份 `.safetensors` 文件即可。请一并保存发布页中的许可、署名和使用条款。三个版本可以独立加载，无需合并或依次安装。GitHub 自动提供的源码压缩包只含文档。

| 文件名 | 大小 | Rank | 推荐强度 | 怎样选 |
| --- | ---: | ---: | ---: | --- |
| `Krea2-Nivea-V8-560.safetensors` | 109.03 MiB | 16 | 1.2 | 文件较小，适合体验早期版本。可用简短的外貌描述辅助还原。 |
| `Krea2-Nivea-V9-2250.safetensors` | 435.94 MiB | 64 | 1.0 | 适合柔和近景、自然表情和银白发色。 |
| `Krea2-Nivea-V9-3250.safetensors` | 435.94 MiB | 64 | 1.0 | 全身或远景可先试这版，双角和结饰较醒目，发丝暗部可能偏紫。 |

V8 与 V9 分别训练。V9 的两个文件来自同一次训练的不同阶段。上表是有限场景下的目视体验，服装、景别和光线都会影响效果。比较版本时，固定提示词、种子和画幅，每次只切换一份角色权重。

## 在 ComfyUI 中使用

1. 自行取得合规的 Krea 2 底模、文本编码器及 VAE。先确认基础文生图能正常运行。本项目在 **Krea 2 Turbo Q4_K_S GGUF** 上做过本地推理验证。
2. 将选中的文件放入 `ComfyUI/models/loras/`，刷新模型列表。GGUF 环境需使用支持 LoRA 补丁的兼容加载器。
3. 在底模加载器与采样器之间接入 **Load LoRA (Model Only)** 或等效的模型 LoRA 节点。选择文件，将 `strength_model` 设为表中数值。保留原有文本编码器连接。
4. 在正向提示词中写一次触发词 **`nivea_nv01`**，随后描述服装、动作和环境。需要完整龙角时可为头顶留出空间。翼根和尾部容易被长发或衣物遮挡，建议检查最终画面。

## 核对文件

将 [SHA256SUMS.txt](SHA256SUMS.txt) 与下载的权重保存在同一目录。Windows 用户在该目录的 PowerShell 中运行以下命令，将输出的哈希与清单中同名文件对应的一行比较。大小写不影响核对。

```powershell
Get-FileHash -Algorithm SHA256 -Path .\Krea2-Nivea-*.safetensors | Format-List Path, Hash
```

Linux 用户可运行 `sha256sum --check --ignore-missing SHA256SUMS.txt` 校验已下载的版本。如校验值不符，请暂停使用并从正式发布页重新下载。

## 作者与致谢

- **ZipZipPipe** 创作了妮薇娅的原始角色设计。感谢作者允许非商业使用。
- **[yapengfan](https://github.com/yapengfan)** 负责角色 LoRA 微调、测试与发布。
- **[Krea.ai, Inc.](https://www.krea.ai/krea-2-licensing)** 提供 Krea 2 基础模型。项目对 Krea 2 Raw 进行了角色 LoRA 微调，独立发布，未获 Krea 官方背书。
- 感谢 Ostris 和 [AI Toolkit](https://github.com/ostris/ai-toolkit) 贡献者提供训练工具。

基础模型的许可与角色的非商业使用范围分别说明于 [LICENSE-KREA.txt](LICENSE-KREA.txt) 和 [TERMS.md](TERMS.md)。请同时遵守 [Krea 可接受使用政策](https://www.krea.ai/acceptable-use-policy)。
