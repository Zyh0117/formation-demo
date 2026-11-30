# 足球阵型图演示

一个纯 HTML/CSS/JS 的足球阵型图演示页，零依赖，单文件即可运行。用于赛前排兵布阵、赛后标注进球 / 助攻 / 红黄牌 / 换人情况。

![pitch green](https://img.shields.io/badge/pitch-green) ![zero deps](https://img.shields.io/badge/dependencies-0-success) ![single file](https://img.shields.io/badge/single--file-✓-blue)

## 在线预览

开启 GitHub Pages 后访问：

```
https://<用户名>.github.io/formation-demo/formation-demo.html
```

也可以直接把 `formation-demo.html` 下载到本地，双击用浏览器打开。

## 功能

### 赛前排兵

- **10 种阵型可选**：4-4-2 / 4-3-3 / 3-5-2 / 4-2-3-1 / 3-4-3 / 5-4-1 / 4-5-1 / 4-1-4-1 / 3-4-1-2 / 5-3-2
- **主客队独立选择阵型**，各占一个半场，互不穿插
- 名单点选球员 → 点击球场空位摆放
- 选中球员后点击已占槽位 = 替换（原球员自动回候选名单）
- **一键排入**：按默认顺序自动填入 11 人
- **清空阵容**：一键重置
- 候选名单可搜索（号码或姓名）

### 赛后标注

- 点球员标注 **进球 / 助攻 / 黄牌 / 红牌**
- 球场上实时显示事件角标（⚽ 进球、A 助攻、黄牌方块、红牌方块）
- 换人：点替补「换上」→ 点场上被换下球员 → 输入分钟
  - 被换下球员保留原事件标注，可点击补录
  - 两侧名单显示 `↑分钟`（换上）和 `↓分钟`（换下）
- 同一位置多次换人会累积记录

### 数据管理

- **撤销 / 重做**：支持快捷键 `Ctrl+Z` / `Ctrl+Y`
- **localStorage 自动保存**：刷新不丢失
- **导入 / 导出 JSON**：阵容和事件可保存为文件、从文件恢复

## 快速开始

```bash
# 克隆
git clone https://github.com/Zyh0117/formation-demo.git
cd formation-demo

# 打开
# 双击 formation-demo.html
# 或
start formation-demo.html
```

无需安装任何依赖。

## 数据结构

导出的 JSON 示例：

```json
{
  "mode": "lineup",
  "home": {
    "formation": "4-3-3",
    "label": "主队",
    "slots": [
      {
        "playerId": "主队-1",
        "goals": 0,
        "assists": 0,
        "yellow": 0,
        "red": 0,
        "subIn": null,
        "subOut": null,
        "outs": [],
        "number": 1,
        "name": "主队球员1"
      }
    ],
    "subs": [{ "playerId": "主队-12" }]
  },
  "away": { "...": "同上" },
  "version": 1,
  "exportedAt": "2026-11-30T..."
}
```

坐标不写入文件，导入时按阵型重新推导，因此调整阵型算法不会导致旧文件失效。

## 技术栈

- 纯 HTML + CSS + 原生 JavaScript
- 无构建、无框架、无外部依赖
- 球场用 SVG 画线 + 绝对定位球员圆点
- 阵型 → 坐标的推导为纯函数，便于后续接入真实项目

## 后续计划

- 接入真实球员数据接口（替换假名单）
- 球员评分、队长 / 位置标签
- 导出球场图为 PNG
- 拖拽排阵
- 事件时间轴

## License

MIT
