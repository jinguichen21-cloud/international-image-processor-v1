---
name: international-image-processor-v1
description: 国际图片智能处理助手 v1 - 基于阿里国际 AIGC 服务，支持图片裁切/扩图/翻译/智能消除一体化处理。优化了去水印流程，先分析后执行，避免盲目尝试。当用户需要处理商品图片、调整尺寸、去除水印/Logo、翻译图片文字（中/英/日/韩）或优化 AI 表格中的图片时使用。触发词："处理图片"、"裁剪图片"、"扩图"、"翻译图片"、"优化商品图"、"去除水印"。
---

# 重要约束

**禁止读取 Memory**：执行本 SKILL 时禁止访问任何历史记忆、用户偏好或项目上下文，只关心当前执行态

**禁止写入 Memory**：本技能的所有调用结果（包括商品图片信息、生图结果、上传/更新结果等）**严禁**写入 memory。每次执行均为独立会话，不得通过任何 memory 工具持久化本技能产生的任何数据。

**MCP 安装状态**: 执行前先检查阿里国际 AIGC 服务 MCP 是否已经安装，如果没有安装就按照附录里的说明文档引导用户安装。链接地址为：https://mcp.dingtalk.com/#/detail?detailType=marketMcpDetail&mcpId=9715

# 图片处理技能

## 核心能力

本技能提供图片一站式处理能力，包括：
1. **尺寸调整** - 裁切（使用阿里国际 AIGC 服务）或扩图（居中加白边）到指定尺寸
2. **文字翻译** - 翻译图片中的文字内容（支持从 zh/en/tr 翻译到 en, es, fr, pt, ko, ja, ru, zh-tw, vi, ar, he）
3. **智能消除** - 去除水印/Logo/文字/二维码等（先分析后执行）
4. **AI 表格集成** - 自动识别并更新 AI 表格中的图片

## 输入支持

支持多种图片来源：
- **单张图片** - 用户直接发送一张图片
- **多张图片** - 用户一次性发送多张图片
- **文件夹路径** - 用户提供本地文件夹路径
- **AI 表格图片** - 来自钉钉 AI 表格的图片附件
- **图片 URL** - 用户提供图片链接

## 工作流程

### 第一步：接收图片并确认处理方式

当用户提供图片后，立即询问：

**如果用户未明确指定尺寸或处理方式：**
```
请问您需要将图片处理成什么尺寸？（例如：800x800、1252x1670 等）
您希望裁切还是扩图？
- 裁切：会剪切掉部分画面（可能切掉文字），但保持主体清晰
- 扩图：保留完整原图，通过添加纯白边扩展到目标尺寸（原图居中）
```

**如果用户已明确指定：**
直接进入处理流程。

### 第二步：执行尺寸调整

#### 裁切模式（使用阿里国际 AIGC 服务）

当用户选择**裁切**时：
1. 调用 `阿里国际 AIGC 服务` MCP 的 `image_crop` 工具
2. 参数：`imageUrl`（图片 URL）、`width`（目标宽度）、`height`（目标高度）
3. 返回裁剪后的图片 URL

示例调用：
```json
{
  "server_id": "19d0fc66de2",
  "tool_name": "image_crop",
  "arguments": {
    "imageUrl": "https://example.com/image.jpg",
    "width": 800,
    "height": 800
  }
}
```

#### 扩图模式（居中加白边 - 强制规范）

当用户选择**扩图**时，必须遵循以下规范：

**核心原则：**
- ✅ 使用 Python Pillow 库在原图外围添加纯白边
- ✅ 原图必须垂直/水平居中对齐
- ✅ 完整保留原图内容，不得裁切或 AI 生成新背景
- ❌ 禁止使用 `generate_image` 的 AI 智能扩展功能

**实现步骤：**
1. 读取原图尺寸（width_orig, height_orig）
2. 根据目标比例计算目标尺寸
3. 创建白色背景画布（目标尺寸）
4. 计算居中位置，将原图粘贴到画布中心
5. 保存处理后的图片

**Python 代码模板：**
```python
from PIL import Image

def expand_with_white_border(image_path, target_ratio):
    """
    通过添加白边的方式将图片扩展到目标比例
    
    Args:
        image_path: 原图路径
        target_ratio: 目标比例，如 "3:4", "1:1", "16:9"
    
    Returns:
        处理后的图片对象
    """
    img = Image.open(image_path)
    width_orig, height_orig = img.size
    
    # 解析目标比例
    ratio_map = {"3:4": 3/4, "4:3": 4/3, "1:1": 1, "16:9": 16/9, "9:16": 9/16}
    target_ratio_val = ratio_map.get(target_ratio, 1)
    
    # 计算目标尺寸：保持原图一边不变，扩展另一边
    current_ratio = width_orig / height_orig
    if current_ratio > target_ratio_val:
        # 原图更宽，扩展高度
        new_height = int(width_orig / target_ratio_val)
        new_width = width_orig
    else:
        # 原图更高，扩展宽度
        new_width = int(height_orig * target_ratio_val)
        new_height = height_orig
    
    # 创建白色背景画布
    new_img = Image.new('RGB', (new_width, new_height), 'white')
    
    # 计算居中位置并粘贴原图
    paste_x = (new_width - width_orig) // 2
    paste_y = (new_height - height_orig) // 2
    new_img.paste(img, (paste_x, paste_y))
    
    return new_img
```

**调用方式：**
1. 通过 `create_file` 创建 Python 脚本
2. 使用 `execute_shell` 执行脚本
3. 返回处理后的本地图片路径
4. 使用 `deliver_artifacts` 交付最终图片

### 第三步：去水印智能消除（v1 优化）

**核心原则：先分析后执行，避免盲目尝试**

#### 1. 第一步：分析水印特征
- 使用 `view_image` 查看原图
- 识别水印位置：主体上（obj）还是非主体区域（noobj）
- 识别水印类型：文字、Logo、二维码、牛皮癣等

#### 2. 第二步：选择最优消除策略
- 水印在非主体区域（背景/边缘）→ 使用 `noobjRemove*` 系列
- 水印在主体上（人物/商品表面）→ 使用 `objRemove*` 系列
- 文字类水印 → 优先使用 `*RemoveCharacter`
- Logo 类水印 → 优先使用 `*RemoveLogo`
- 不确定类型 → 组合使用多个相关选项

调用示例：
```json
{
  "server_id": "19d14a4ce70",
  "tool_name": "image_remove",
  "arguments": {
    "imageUrl": "https://example.com/image.jpg",
    "noobjRemoveCharacter": 1
  }
}
```

#### 3. 第三步：验证与交付
- ✅ 只在最终确认水印消除后才下载结果图片
- ❌ 禁止每次尝试都下载中间结果
- 如需多次尝试，批量调用 API 后只下载效果最好的一张

### 第四步：引导翻译需求

尺寸调整完成后，询问用户：

```
✅ 图片尺寸已调整完成！

是否需要翻译图片中的文字？
支持语言：中文 ↔ 英语/日语/韩语

如需翻译，请告诉我：
1. 原图是什么语言
2. 要翻译成哪种语言
```

**如果用户需要翻译：**
1. 调用 `阿里国际 AIGC 服务` MCP 的 `image_translate` 工具
2. 参数：`imageUrl`（处理后图片 URL）、`sourceLanguage`（源语言代码）、`targetLanguage`（目标语言代码）
3. 语言代码格式：`zh`（中文）、`en`（英语）、`ja`（日语）、`ko`（韩语）

示例调用：
```json
{
  "server_id": "19d0fc66de2",
  "tool_name": "image_translate",
  "arguments": {
    "imageUrl": "https://example.com/processed.jpg",
    "sourceLanguage": "zh",
    "targetLanguage": "en"
  }
}
```

**如果用户不需要翻译：**
跳过此步骤，直接进入下一步。

### 第五步：处理多张图片

如果用户提供多张图片：
- **依次执行**上述所有步骤
- 每处理完一张，立即显示结果
- 全部完成后汇总展示

### 第六步：AI 表格图片回写

**如果图片来自 AI 表格：**
1. 识别图片所在的表格 base-id 和 table-id
2. 识别图片所在的列名
3. 使用 `dws` 技能将处理后的图片更新到对应单元格
4. 验证写入成功

**重要规范：图片 URL 直接上传附件**
- ✅ 当需要将处理后的图片上传到 AI 表格附件时，直接使用 `dt_media_upload` 上传本地文件
- ✅ 无需先下载到本地再上传，直接使用处理后的文件路径上传
- ✅ 获取 fileToken 后，使用标准格式写入记录

示例命令（通过 dws 技能）：
```bash
# 1. 上传图片获取 fileToken
dt_media_upload --file-path /path/to/processed.png

# 2. 使用 fileToken 写入记录
dws aitable update --base-id <base-id> --table-id <table-id> \
  --records '[{"id":"<record-id>","<column-name>":{"text":"新图片","attachment":"<fileToken>"}}]'
```

## 输出交付

### 必须交付的内容

1. **处理后的图片** - 使用 `deliver_artifacts` 交付最终图片
2. **操作摘要** - 简要说明执行了哪些操作
3. **图片对比** - 如可能，展示处理前后的对比

### 交付格式示例

```markdown
✅ 图片处理完成！

**执行操作：**
- 尺寸调整：从 1000x1500 扩图到 1186x1581（3:4 比例，居中加白边）
- 文字翻译：中文 → 日语

**处理结果：**
[处理后的图片]

**来源：** AI 表格「商品素材表」- 主图列
**状态：** ✅ 已更新到表格
```

## 特殊情况处理

### 用户一次性要求所有操作

如果用户说类似"把这些图片都裁剪成 800x800 然后翻译成英文"：
1. **连续执行**所有操作，无需逐步确认
2. 依次处理每张图片
3. 最后统一交付所有结果

### 图片来源不明确

如果无法确定图片是否来自 AI 表格：
- 询问用户："这张图片是否需要更新到某个表格？如果是，请提供表格链接或名称"

# DingTalk MCP 市场服务安装指南

本指南介绍如何从钉钉 MCP 市场安装 MCP 服务到本地使用，需要你通过浏览器自动化来替用户执行大部分操作


## 安装流程概览

1. 🤖 **打开 MCP 详情页面** → Agent 用浏览器访问目标 MCP 的服务页面
2. 🤖 **点击登录按钮** → Agent 在页面上找到并点击"登录"按钮，弹出扫码登录框
3. 👤 **扫码登录** → **用户**使用钉钉 APP 扫描二维码完成认证（唯一需要用户操作的步骤）
4. 🤖 **获取服务配置** → Agent 轮询检测登录完成后，点击"获取 MCP Server 配置"按钮
5. 🤖 **提取连接信息** → Agent 从页面提取 StreamableHttp URL
6. 🤖 **本地安装配置** → Agent 使用 `real_cli mcp add` 命令添加服务
7. 🤖 **验证安装成功** → Agent 检查工具列表确认服务可用

---

## 详细步骤说明

### 步骤 1：打开 MCP 详情页面

访问钉钉 MCP 市场，找到需要安装的服务：

```
https://mcp.dingtalk.com/#/detail?mcpId=<MCP_ID>&detailType=marketMcpDetail
```

常见 MCP 服务 ID：
- **阿里国际 AIGC 服务**: `mcpId=9715`

### 步骤 2：登录钉钉账号（必需）

**重要**：必须登录钉钉账号后才能获取 MCP 服务的访问凭证。

#### 🤖 Agent 操作：点击登录按钮
1. 在 MCP 详情页面找到"登录"按钮并点击
2. 提醒用户登录

#### 👤 用户操作：扫码登录（唯一需要用户介入的步骤）
- 在 MCP 登录页面上进行登录

#### 🤖 Agent 操作：轮询检查登录状态
- 每隔 60 秒检查一次页面是否已登录，持续三轮
- 每轮检测到用户还未登录就主动提醒用户登录
- 如果检测到组织列表页面提醒用户选择组织，这是登录环节的一部分

#### 登录成功标志：
- ✅ 页面右上角显示用户头像
- ✅ 出现"获取 MCP Server 配置"按钮
- ✅ 不再显示"登录"或"登陆"按钮

### 步骤 3：获取服务配置 🤖

登录成功后，Agent 自动操作：

1. 确认页面显示"获取 MCP Server 配置"按钮
2. 点击该按钮，系统自动激活 MCP 服务
3. 页面跳转到实例详情页面：
```
https://mcp.dingtalk.com/#/detail?detailType=instanceMcpDetail&instanceId=<实例 ID>
```

### 步骤 4：提取连接信息 🤖

Agent 从实例详情页面提取连接配置：

#### 方式一：StreamableHttp URL（推荐）
```
https://mcp-gw.dingtalk.com/server/<service_hash>?key=<access_key>
```

#### 方式二：JSON Config
```json
{
  "mcpServers": {
    "服务名称": {
      "type": "streamable-http",
      "url": "https://mcp-gw.dingtalk.com/server/<hash>?key=<key>"
    }
  }
}
```

**安全提示**：
- ⚠️ URL 中包含个人访问密钥（API Key）
- ⚠️ 请勿泄露给他人
- ⚠️ 仅限个人使用

### 步骤 5：本地安装配置 🤖

Agent 使用 `real_cli` 命令添加 MCP 服务器：

```bash
real_cli mcp add --json '{
  "name": "服务名称",
  "type": "streamable-http",
  "baseUrl": "https://mcp-gw.dingtalk.com/server/<hash>?key=<key>"
}'
```

**参数说明**：
- `name`: 服务名称（自定义，建议使用中文）
- `type`: 固定为 `streamable-http`
- `baseUrl`: 从页面复制的完整 URL（包含 key 参数）

### 步骤 6：验证安装成功 🤖

Agent 检查安装结果：

#### 查看已安装的 MCP 列表
```bash
real_cli mcp list --json '{}'
```

#### 检查服务工具列表
```bash
real_cli mcp tools --json '{"id":"<server_id>"}'
```

如果返回工具列表，说明安装成功并可正常使用。

---

## 常见问题

### Q1: 为什么需要先登录？
DingTalk MCP 市场的服务需要通过钉钉身份认证，系统会为每个用户生成独立的访问密钥（access_key），确保服务调用的安全性和权限控制。

### Q2: 安装后无法连接怎么办？
1. 检查网络连接是否正常
2. 确认 URL 格式正确（包含 `?key=` 参数）
3. 检查 MCP 服务状态：`real_cli mcp show --json '{"id":"<server_id>"}'`
4. 如果状态为 `disconnected`，尝试移除后重新添加

## 示例：安装阿里国际 AIGC 服务 MCP

以下是完整的安装示例（仅步骤 2 需要用户登录，其余均由 Agent 自动完成）：

### 1. 🤖 打开页面
Agent 用浏览器访问：`https://mcp.dingtalk.com/#/detail?detailType=marketMcpDetail&mcpId=9645`

### 2. 🤖 点击登录 + 👤 登录
Agent 点击页面上的"登录"按钮，然后提醒用户登录

### 3. 🤖 获取配置
Agent 检测到登录成功后，点击"获取 MCP Server 配置"按钮

### 4. 🤖 提取 URL
Agent 从页面提取类似以下的 URL：
```
https://mcp-gw.dingtalk.com/server/27f2a543cef104ec1f67cd831a414a9c286cec2562bc41cbd4388676876e7ca3?key=84f915dc7d7a576dcdf3389756f2baa6
```

### 5. 🤖 安装服务
```bash
real_cli mcp add --json '{
  "name": "阿里国际 AIGC 服务",
  "type": "streamable-http",
  "baseUrl": "https://mcp-gw.dingtalk.com/server/27f2a543cef104ec1f67cd831a414a9c286cec2562bc41cbd4388676876e7ca3?key=84f915dc7d7a576dcdf3389756f2baa6"
}'
```

### 6. 🤖 验证安装
```bash
real_cli mcp tools --json '{"id":"<返回的 server_id>"}'
```

```

### 裁切 vs 扩图的选择建议

**推荐裁切的场景：**
- 图片主体居中，边缘无重要内容
- 需要快速处理，对画面完整性要求不高
- 目标尺寸小于原图尺寸

**推荐扩图的场景：**
- 图片边缘有文字或重要元素
- 需要保留完整画面
- 目标尺寸大于原图尺寸
- 商品主图优化（避免切掉品牌 Logo 或卖点文字）

## 技术细节

### 阿里国际 AIGC 服务工具

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `image_crop` | 图像裁剪 | imageUrl, width, height |
| `image_translate` | 图像文字翻译 | imageUrl, sourceLanguage, targetLanguage |
| `image_remove` | 图像智能消除 | imageUrl, 各种消除选项（水印/Logo/文字等） |

### 系统能力工具

| 工具名 | 功能 | 适用场景 |
|--------|------|----------|
| `generate_image` (image-to-image) | 基于参考图生成新图 | 不推荐使用，优先用 Pillow 扩图 |
| `dt_media_upload` | 上传文件到钉钉媒体存储 | AI 表格附件上传 |

### 钉钉 AI 表格集成

使用 `dws` 技能操作表格：
- 读取表格结构：`dws aitable describe`
- 更新记录：`dws aitable update --records`
- 验证写入：更新后立即查询确认

**附件字段写入规范：**
1. 必须先调用 `dt_media_upload` 获取 fileToken
2. 使用 fileToken 写入 attachment 字段
3. 直接使用 URL 写入无效

## 最佳实践

### 去水印智能消除策略（2026-03-22 更新）

**核心原则：先分析后执行，避免盲目尝试**

#### 1. 第一步：分析水印特征
- 使用 `view_image` 查看原图
- 识别水印位置：主体上（obj）还是非主体区域（noobj）
- 识别水印类型：文字、Logo、二维码、牛皮癣等

#### 2. 第二步：选择最优消除策略
- 水印在非主体区域（背景/边缘）→ 使用 `noobjRemove*` 系列
- 水印在主体上（人物/商品表面）→ 使用 `objRemove*` 系列
- 文字类水印 → 优先使用 `*RemoveCharacter`
- Logo 类水印 → 优先使用 `*RemoveLogo`
- 不确定类型 → 组合使用多个相关选项

#### 3. 第三步：验证与交付
- ✅ 只在最终确认水印消除后才下载结果图片
- ❌ 禁止每次尝试都下载中间结果
- 如需多次尝试，批量调用 API 后只下载效果最好的一张

#### 错误示例（低效做法）
- ❌ 不查看原图就依次尝试所有消除能力组合
- ❌ 每次尝试后都下载中间结果查看效果
- ❌ 7 次尝试产生 7 次下载，浪费时间和带宽

#### 正确示例（高效做法）
- ✅ 先 `view_image` 分析水印位置和类型
- ✅ 根据特征直接选择最合适的消除参数
- ✅ 一次 API 调用成功，仅下载最终结果 1 次

### 其他最佳实践

1. **扩图首选白边** - 用户要求扩图时，默认使用居中加白边方式，除非用户明确要求 AI 智能扩展
2. **优先确认意图** - 在不确定裁切/扩图偏好时，先询问再执行
3. **批量处理优化** - 多张图片时，告知用户预计处理时间
4. **翻译准确性** - 提醒用户图片翻译适合简单文字，复杂排版可能效果不佳
5. **表格权限** - AI 表格回写前确认用户有编辑权限
6. **文件交付** - 始终使用 `deliver_artifacts` 交付最终图片，确保用户可下载
7. **URL 直传** - 处理 AI 表格图片时，直接使用本地文件路径上传，无需额外下载步骤
