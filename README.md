# 坦克大战 Tank Battle

一个用纯 HTML5 + Canvas + 原生 JavaScript 实现的经典 Battle City 风格坦克大战，**单文件、零依赖、双击即玩**。

## 在线试玩

把仓库部署到 GitHub Pages 即可在浏览器中直接玩：
仓库 → **Settings → Pages → Branch: main / root** → 保存。
之后访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 玩法

- 操控黄色坦克，击毁所有红/绿/灰敌方坦克即可过关。
- 保护底部中央的 ★ 基地，基地被击中即 **Game Over**。
- 每关敌方坦克总数随关卡递增，速度和射速也会增强。
- 损失全部生命也会结束游戏。

## 操作

| 按键 | 作用 |
| --- | --- |
| `W` `A` `S` `D` 或 方向键 | 移动 |
| `Space` 或 `J` | 射击 |
| `P` | 暂停 / 继续 |
| `R` | 立即重新开始 |

## 地形

| 显示 | 含义 |
| --- | --- |
| 砖墙 | 可被子弹打掉 |
| 钢墙 | 普通子弹无法摧毁 |
| 水域 | 坦克不能进入，子弹可穿过 |
| 草地 | 覆盖坦克，可作隐蔽 |
| ★ 基地 | 必须守住 |

## 运行

直接双击 `index.html` 用浏览器打开即可。也可以用任意静态服务器：

```bash
# Python 3
python -m http.server 8000
# 或 Node
npx serve .
```

## 文件结构

```
tank-battle/
├── index.html    # 全部游戏代码 (HTML / CSS / JS 单文件)
└── README.md
```

## 技术要点

- **Canvas 2D** 渲染，像素风 (`image-rendering: pixelated`)。
- 地图采用 **26×26 大格 × 4 子块** 结构，让子弹能正好打掉半堵砖。
- 简单状态机 `menu / playing / paused / win / over`。
- 敌方坦克分 4 个等级，颜色、速度、射速、子弹速度均不同。
- 使用 WebAudio 即时合成射击 / 爆炸音效，无外部资源依赖。

## License

MIT
