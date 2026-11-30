# Web Tishici · 通用 AI 前端提示词库

把模糊的“做得高级一点”，变成 AI 编程工具可执行、可验收的前端设计规范。

适用于 Codex、Claude Code、Cursor、OpenCode、Roo Code 等 AI 编程助手。

## 快速开始

1. 复制 [PROMPT.md](./PROMPT.md) 的主提示词。
2. 提供页面需求、目标用户与参考截图。
3. 按需叠加 [styles/dark-saas-dashboard.md](./styles/dark-saas-dashboard.md)。
4. 使用提示词中的验收清单检查实现。

## 视觉示例

> 下图是本仓库制作的风格示意图，不是目标线上网站的真实截图。

![深色 SaaS 管理后台示例](./examples/dashboard-preview.svg)

## 目录

- [PROMPT.md](./PROMPT.md) — 通用前端主提示词
- [COMPONENTS.md](./COMPONENTS.md) — 组件、布局与交互规范
- [styles/](./styles/) — 可叠加的视觉风格模板
- [examples/](./examples/) — 示意图与使用示例

## 核心原则

- 先理解项目与信息架构，再写代码。
- 用户提供的参考图优先于默认风格。
- 统一 Design Tokens，避免页面各自为政。
- 所有可点击控件都必须有真实行为。
- 响应式、可访问性、加载/空/错状态属于交付范围。
- 不擅自更换技术栈或破坏已有功能。

## License

MIT
