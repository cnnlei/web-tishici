# 前端组件与布局规范

## 页面骨架
```text
Application
├── Sidebar (Brand / Navigation / Account)
├── Topbar (Breadcrumb / Global actions / User menu)
└── Main
    ├── Page heading
    ├── Toolbar / Filters
    └── Content (Cards / Table / Chart / Form)
```
按业务选择需要的区域，不要求每页全部出现。

## 间距尺度
| Token | 值 | 用途 |
|---|---:|---|
| space-1 | 4px | 图标与文字 |
| space-2 | 8px | 紧凑控件间距 |
| space-3 | 12px | 表单字段内部 |
| space-4 | 16px | 卡片内边距 |
| space-6 | 24px | 内容分组 |
| space-8 | 32px | 大区块间距 |

保持 4px 基础网格，避免混用大量相近数值。

## 圆角、边框与层级
- 小控件 4–6px；输入框/按钮 6–9px；卡片 10–14px；弹窗 12–16px。
- 边框优先使用低对比中性色。
- 用背景层级和留白组织内容，避免每个元素都加边框和阴影。

## 状态矩阵
| 组件 | 必须覆盖 |
|---|---|
| Button | default / hover / active / focus / disabled / loading |
| Input | empty / filled / focus / invalid / disabled |
| Select | closed / open / selected / disabled |
| Navigation | default / hover / active |
| Table | loading / populated / empty / error |
| Modal | open / submitting / success / error |
| Toast | success / warning / error / info |

## 表格
- 表头简洁，正文行高舒适；数字列右对齐。
- 状态列使用语义化 badge；行操作保持一致。
- 空状态解释原因并给出下一步操作。
- 数据较多时提供分页或虚拟滚动。

## 图标与动效
- 全站使用一套图标系统，统一 16 / 18 / 20 / 24px 尺寸。
- 图标按钮必须有 tooltip 或可访问名称。
- 过渡建议 120–200ms；避免持续呼吸和大范围位移。
- 尊重系统减少动态效果设置。
