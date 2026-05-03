# 坦克大战 (Tank Battle)

一个使用 HTML5 Canvas 和原生 JavaScript 制作的经典坦克大战游戏。

## 在线试玩

直接在浏览器中打开 `index.html` 即可开始游戏。

## 操作说明

| 按键 | 功能 |
|------|------|
| W / ↑ | 向上移动 |
| S / ↓ | 向下移动 |
| A / ← | 向左移动 |
| D / → | 向右移动 |
| 空格键 | 射击 |

## 游戏规则

- 控制绿色坦克消灭所有红色敌方坦克
- 砖墙可以被子弹摧毁，钢墙无法摧毁
- 消灭 15 辆敌方坦克即可获胜
- 玩家有 3 条生命

## 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- 无外部依赖

## 本地运行

```bash
# 克隆仓库
git clone <仓库地址>

# 进入目录
cd tank-battle

# 用浏览器打开
open index.html
```

或者使用任意本地服务器：

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

## 预览

![游戏截图](./screenshot.png)
