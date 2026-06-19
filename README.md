# ImageGenBySeed 🎨

> 一键生成图片的通用技能，懒人版开箱即用。火山引擎有免费额度，直接安装到 Codex / Claude Code / Cursor / Trae 等 AI 客户端即可使用，也可以单独运行脚本生成图片。

**主打一个省事：不用自己配置环境，不用申请 OpenAI Key，火山引擎免费额度就够日常用。**

## ✨ 功能特点

- 🖼️ **图片生成**：一句话描述，生成各种风格图片（照片、插画、3D、像素、手绘...）
- 🎨 **图片编辑**：修改局部、换背景、改风格、加物体、去物体
- 🧹 **自动抠图/去背景**：自带色键抠图脚本，生成绿幕背景后一键去背出透明 PNG
- 📦 **批量生成**：一次生成多张变体，或批量跑多个 prompt
- 🔧 **高度可配置**：尺寸、数量、风格、比例、种子、输出格式都能调
- 🆓 **免费额度**：火山引擎（字节跳动）有免费调用额度，普通使用基本够
- ⚙️ **兼容多客户端**：可作为 skill 直接装到 Codex / Claude Code / Cursor / Trae 中
- 🔌 **OpenAI 兼容**：支持切换到 OpenAI 官方 API、Azure OpenAI、或任何兼容端点

## 🏃 懒人快速开始

**最快方式：作为 skill 安装到你的 AI 客户端**

```bash
# 克隆到你的技能目录
git clone https://github.com/ZhangYang2297/ImageGenBySeed.git ~/.codex/skills/imagegen

# 或者 Windows PowerShell
git clone https://github.com/ZhangYang2297/ImageGenBySeed.git $env:USERPROFILE\.codex\skills\imagegen
```

装好之后，直接跟 AI 说：

```
"帮我生成一张赛博朋克风格的猫头像"
```

它就会自动调用这个技能生成图片。

---

## 🔑 环境准备：获取火山引擎 API Key

> 如果你已经有 OpenAI API Key 也能用，不过火山引擎新用户有免费额度，推荐先用这个。

### 步骤 1：注册火山引擎

1. 打开 [火山引擎官网](https://www.volcengine.com/) 注册账号
2. 搜索「豆包大模型」或「图像生成」进入控制台
3. 开通 **豆包图像生成** 服务（新用户有免费额度）

### 步骤 2：获取 API Key

1. 进入火山引擎控制台
2. 找到「API Key 管理」或「访问密钥」
3. 创建新的 API Key（AK/SK 形式）
4. 记录你的 `API Key` 和 `Secret Key`

### 步骤 3：设置环境变量

**Windows PowerShell（临时，当前窗口有效）：**
```powershell
$env:VOLCENGINE_API_KEY = "你的API Key"
$env:VOLCENGINE_SECRET_KEY = "你的Secret Key"
```

**Windows PowerShell（永久，用户级）：**
```powershell
[Environment]::SetEnvironmentVariable("VOLCENGINE_API_KEY", "你的API Key", "User")
[Environment]::SetEnvironmentVariable("VOLCENGINE_SECRET_KEY", "你的Secret Key", "User")
```

**Mac / Linux：**
```bash
export VOLCENGINE_API_KEY="你的API Key"
export VOLCENGINE_SECRET_KEY="你的Secret Key"
# 写入 ~/.bashrc 或 ~/.zshrc 永久生效
```

> 💡 如果你用的是 OpenAI 官方 Key，设置 `OPENAI_API_KEY` 环境变量也可以。

---

## 🚀 直接使用脚本生成图片

### 生成单张图片

```bash
python scripts/image_gen.py generate "一只可爱的柴犬坐在樱花树下，阳光明媚"
```

### 指定尺寸和数量

```bash
python scripts/image_gen.py generate "赛博朋克城市夜景" \
  --size 1024x1024 \
  --n 4 \
  --model doubao-seedream-4
```

### 图片编辑（局部修改）

```bash
python scripts/image_gen.py edit input.png "把天空换成极光"
```

### 批量生成

```bash
python scripts/image_gen.py generate-batch \
  --prompts prompts.txt \
  --output-dir ./output
```

### 去背景（色键抠图）

```bash
python scripts/remove_chroma_key.py input.png output.png
```

---

## ⚙️ 常用参数

| 参数 | 说明 | 默认值 |
|---|---|---|
| `prompt` | 图片描述提示词 | 必填 |
| `--model` | 使用的模型，如 `doubao-seedream-4` / `gpt-image-1` | 默认模型 |
| `--size` | 图片尺寸，如 `512x512`、`1024x1024`、`1024x768` | `1024x1024` |
| `--n` | 生成数量（变体个数） | `1` |
| `--seed` | 随机种子，相同种子 + 相同 prompt 生成相似图片 | 随机 |
| `--output-dir` | 输出目录 | 当前目录 |
| `--output-format` | 输出格式：`png` / `webp` / `jpeg` | `png` |
| `--quality` | 图片质量，如 `standard` / `hd` | `standard` |
| `--style` | 风格预设（vivid/natural 等，视模型而定） | 无 |
| `--background` | 背景色/透明（部分模型支持 `transparent`） | 无 |

---

## 📂 项目结构

```
ImageGenBySeed/
├── SKILL.md                    # Codex Skill 定义文件
├── skill.md                    # skill 入口（同上别名）
├── README.md                   # 使用说明（你正在看的）
├── LICENSE.txt                 # 开源协议
├── scripts/
│   ├── image_gen.py            # 主脚本：生成/编辑/批量生成图片
│   └── remove_chroma_key.py    # 辅助脚本：色键抠图去背景
├── references/                 # 参考文档
│   ├── cli.md
│   ├── prompting.md
│   ├── sample-prompts.md
│   ├── image-api.md
│   └── codex-network.md
├── agents/
│   └── openai.yaml             # 元数据
└── assets/
    ├── imagegen.png
    └── imagegen-small.svg
```

---

## 🔌 安装到 AI 客户端

### Codex

```bash
# 复制到 Codex skills 目录
git clone https://github.com/ZhangYang2297/ImageGenBySeed.git ~/.codex/skills/imagegen
```

### Claude Code

```bash
# 作为 Claude Code 的 skill 使用
mkdir -p ~/.claude/skills
git clone https://github.com/ZhangYang2297/ImageGenBySeed.git ~/.claude/skills/imagegen
```

### Cursor / Trae

复制整个项目目录到对应工具的 skills/extensions 目录，然后在设置里启用即可。

---

## 📝 使用小技巧

1. **提示词越详细越好**：描述风格、光线、构图、色调、视角，生成效果越接近预期
2. **用种子复现**：找到满意的图片后记下 seed，下次微调 prompt 可以保持风格一致
3. **批量变体**：生成 4 张不同变体，再选最喜欢的做进一步调整
4. **透明背景**：先让 AI 生成"纯色绿幕背景"的图，再用 `remove_chroma_key.py` 一键去背
5. **省额度技巧**：先用 512x512 小尺寸出效果，满意了再生成 1024 或更高清版本

---

## 🔮 后续优化计划

- [x] ✅ 火山引擎免费额度支持，开箱即用
- [x] ✅ 图片生成 / 编辑 / 批量生成 / 抠图
- [x] ✅ 可作为 skill 安装到 Codex / Claude Code / Cursor / Trae
- [ ] 🚧 支持更多图像模型：Midjourney / Stable Diffusion 接口
- [ ] 🚧 **本地部署模型（Flux / SDXL 等），真正实现完全免费、离线使用**
- [ ] 🚧 Web UI 可视化界面，点点鼠标生成图片
- [ ] 🚧 图像编辑增强：精确局部重绘、可控生成
- [ ] 🚧 模型切换界面和额度管理

---

## 📜 License

MIT License

---

> 💡 有问题欢迎提 Issue，觉得好用可以 Star ⭐ 一下
