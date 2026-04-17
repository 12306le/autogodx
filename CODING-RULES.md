# 编码约束

1. 只能使用本 skill 包内**显式出现**的对象名、方法名、属性名、常量名。
2. 英文方法名优先查 `demo-whitelist-en.md` 和 `demo-*.md`。
3. 中文 API 名称只能按原文使用；**禁止自行翻译**成猜测的 `camelCase` / `snake_case` 英文函数。
4. 如果用户要求的能力在文档里找不到：
   - 先明确说“当前文档未找到该 API/函数”；
   - 再给出替代方案、伪代码，或说明需要补充文档。
5. 不要默认引入 Node.js、浏览器、Auto.js、AutoX.js、第三方 npm 包 API，除非文档里明确出现。
6. 运行时按 **Rhino JavaScript / Android 脚本环境** 处理；避免使用 `async/await`、ESM `import/export`、未文档化的 `Promise` 用法。
7. 涉及点击、滑动、OCR、截图、悬浮窗、ROOT/Shizuku、无障碍权限时，先检查权限和前置条件。
8. 产出代码时，优先引用最接近的 demo 写法，再补必要注释；不要混写多种风格。
