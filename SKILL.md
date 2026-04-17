---
name: aigame-android-skill
description: AIGame / AutoGOD Android 自动化脚本技能包。适用于编写 Rhino JavaScript 脚本、无障碍自动化、应用管理、截图/OCR、图像识别、UI 构建、悬浮窗、文件存储、网络请求、多线程、ROOT/Shizuku 场景。仅允许使用本技能包中显式出现的 API；若文档未出现某函数，必须明确说明未找到，禁止臆造。
---

# AIGame / AutoGOD Android 自动化脚本技能

在用户要求编写、修改、解释、排错 AIGame / AutoGOD 脚本时使用本技能。

## 先读这些文件

1. `CODING-RULES.md`
2. `demo-whitelist-en.md`
3. `api-whitelist-zh.md`
4. `INDEX.md`
5. `DOCS-INDEX.md`

## 核心约束

- **只能使用本 skill 包内显式出现的 API 名称。**
- **英文方法名以 `demo-whitelist-en.md` 和 `demo-*.md` 为准。**
- **不要把中文方法名自行翻译成英文函数。**
- 若用户要的函数不在文档里，必须直接说“当前文档未找到该 API/函数”。
- 按 **Rhino JavaScript / Android 脚本环境** 生成代码，不要默认使用 Node.js、浏览器 API、第三方 npm 包。

## 推荐查阅路径

### 1) 先找最接近的示例

优先查 `demo-*.md`。这些文件已完整覆盖原始 `demos/*.txt` 示例内容，但按模块重组，便于 AI 检索。

### 2) 再查详细 API

详细文档以 `docs/*.md` 为准。`docs/` 目录完整保留了原始详细文档，避免因为合并文档缺段导致 API 丢失。

- 通用引导：`docs/guide-index.md`、`docs/index.md`
- 中文 API：`docs/api_cn-*.md`
- 英文 API：`docs/api_en-*.md`
- 中文 UI：`docs/ui_cn-*.md`
- 英文 UI：`docs/ui_en-*.md`

具体文件名先看 `DOCS-INDEX.md` 再打开对应文件。

## 输出代码时的要求

1. 先匹配对应 `demo-*.md`。
2. 再打开对应 `docs/*.md` 核对参数、对象成员、返回值。
3. 尽量贴近官方示例风格。
4. 涉及权限的代码要加前置检查。
5. 涉及 UI/界面切换要加等待与判空。
6. 不确定的方法名不要猜，先回退到文档里确实存在的方法。

## 发现文档冲突时

- **示例能证明英文方法名存在**：可按示例写。
- **只有中文文档有描述、示例里没有英文函数名**：不要自己翻译英文名。
- **合并文档与 `docs/*.md` 有差异**：以 `docs/*.md` 原文为准。
