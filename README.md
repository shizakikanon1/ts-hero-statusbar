# ts-hero-statusbar

《转生ts勇者》角色卡的**勇者之书**状态栏构建产物，供 jsDelivr 直接分发。

## 用法

角色卡内 `正则/状态栏界面.html` 通过 jsDelivr 加载本仓库的构建产物：

```
https://testingcf.jsdelivr.net/gh/shizakikanon1/ts-hero-statusbar@{COMMIT}/ts-hero-statusbar-index.html
```

正则把 `<StatusPlaceHolderImpl/>` 替换成一段 `<body><script>…document.write(bundle)…</script></body>`，
在酒馆助手渲染的 iframe 里执行，读取当前楼层的 MVU `stat_data`。

## 文件

| 文件 | 说明 |
|------|------|
| `ts-hero-statusbar-index.html` | 单文件构建产物（Vue 运行时 + 组件 + 样式全部内联） |

## 内容

- **表 / 里双视角**：表模式读 `伪装名称/伪装效果/伪装描述`，点右上角 📖 切到里模式后读 `真实名称/真实效果/真实描述`，并在里模式额外展开敏感度面板、把魔力条换成欲望条、把职业换成「堕落勇者」。
- **四个分页**：状态（敏感度 / 状态 / 技能）、行囊（物品）、任务、队伍（好感度 / 欲望度 / 互动权限）。
- 数据来自 MVU Zod 变量：`世界`、`勇者`、`队友`。

## 构建

产物由角色卡工程的 `前端/` 目录构建（Vite + Vue 3 + vite-plugin-singlefile）：

```
cd 前端
pnpm install
pnpm build   # → dist/界面/状态栏/index.html
```

更新流程：改 `前端/界面/状态栏/**` → `pnpm build` → 覆盖本仓库的 `ts-hero-statusbar-index.html` → 提交 → 把新 commit 写进角色卡的 `正则/状态栏界面.html`。
