# 足球阵型图演示

一个纯 HTML/CSS/JS 的足球阵型图演示页，零依赖，单文件即可运行。支持 11 人制与 8 人制阵型，用于赛前排兵布阵、赛后标注进球 / 助攻 / 红黄牌 / 换人 / 乌龙球 / 点球 / 受伤 / 教练牌等情况，并可导出为 PNG 图片。

![pitch green](https://img.shields.io/badge/pitch-green) ![zero deps](https://img.shields.io/badge/dependencies-0-success) ![single file](https://img.shields.io/badge/single--file-%E2%9C%93-blue)

## 在线预览

开启 GitHub Pages 后访问：

```
https://<用户名>.github.io/formation-demo/formation-demo.html
```

也可以直接把 `formation-demo.html` 下载到本地，双击用浏览器打开。

## 功能

### 赛前排兵

- **赛制切换**：支持 11 人制 / 8 人制，切换后阵型下拉与球场槽位自动调整
- **11 人制 10 种阵型**：4-4-2 / 4-3-3 / 3-5-2 / 4-2-3-1 / 3-4-3 / 5-4-1 / 4-5-1 / 4-1-4-1 / 3-4-1-2 / 5-3-2
- **8 人制 6 种阵型**：3-3-1 / 2-3-2 / 3-2-2 / 4-2-1 / 2-4-1 / 4-1-2
- **主客队独立选择阵型**，各占一个半场，互不穿插
- 名单点选球员 → 点击球场空位摆放
- 选中球员后点击已占槽位 = 替换（原球员自动回候选名单）
- **槽位显示位置名**：空位圈内与已摆放球员号码上方均显示位置缩写（如 GK / CB / CM / ST）
- **一键排入**：按当前赛制自动填入 11 人或 8 人
- **清空阵容**：一键重置
- 候选名单可搜索（号码或姓名）

### 赛后标注

- 点球员标注 **进球 / 助攻 / 黄牌 / 红牌**
- **更多事件类型**：乌龙球、点球进球、点球射失、受伤（红十字）
- **队长标记（C）**：金色袖标，同队唯一约束，换人后不自动继承，由用户重新指定
- **教练牌**：两侧名单面板顶部入口，独立加减教练黄牌 / 红牌
- 球场上实时显示事件角标（⚽ 进球、紫「乌」乌龙、A 助攻、蓝「点」点球进、灰「失」点球失、红「✚」受伤、黄牌方块、红牌方块、金 C 队长）
- 换人：点替补「换上」→ 点场上被换下球员 → 输入分钟
  - 被换下球员保留原事件标注，可点击补录
  - 两侧名单显示 `↑分钟`（换上）和 `↓分钟`（换下）
- 同一位置多次换人会累积记录

### 导出与数据管理

- **导出 PNG 图片**：将当前阵型图（含所有事件角标、队长袖标、教练牌）导出为高清 PNG，零依赖离线可用
- **撤销 / 重做**：支持快捷键 `Ctrl+Z` / `Ctrl+Y`
- **localStorage 自动保存**：刷新不丢失，兼容旧版本存档（缺省字段安全回填）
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
  "mode": "stats",
  "squadSize": 11,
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
        "ownGoals": 0,
        "penScored": 0,
        "penMissed": 0,
        "injury": false,
        "captain": false,
        "subIn": null,
        "subOut": null,
        "outs": [],
        "number": 1,
        "name": "主队球员1"
      }
    ],
    "subs": [{ "playerId": "主队-12" }],
    "coach": { "yellow": 0, "red": 0 }
  },
  "away": { "...": "同上" },
  "version": 1,
  "exportedAt": "2026-12-01T..."
}
```

说明：
- `squadSize` 记录赛制（`11` 或 `8`），导入时若阵型与赛制不匹配会自动回落到该赛制的主客队默认阵型。
- 坐标不写入文件，导入时按阵型重新推导，因此调整阵型算法不会导致旧文件失效。
- `outs[]` 记录被换下球员的事件快照，元素结构与 `slots[]` 项一致（含 `ownGoals` / `penScored` / `penMissed` / `injury` 等）。
- `number` / `name` / `label` 仅在导出 JSON 时补全，便于阅读；内部存储只保留 `playerId`。

## 技术栈

- 纯 HTML + CSS + 原生 JavaScript
- 无构建、无框架、无外部依赖
- 球场用 SVG 画线 + 绝对定位球员圆点
- 阵型 → 坐标的推导为纯函数（`buildSlots`），便于后续接入真实项目
- 导出 PNG 采用自包含 SVG → Canvas 2× 绘制 → `toBlob`，避免外部字体/图片导致的画布污染

## 后续计划

- 接入真实球员数据接口（替换假名单）
- 球员评分标签
- 拖拽排阵
- 事件时间轴
- VAR 取消进球 / 红牌（涉及反向数据模型，暂缓）
