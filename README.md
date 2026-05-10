# 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas + JavaScript 制作的经典坦克大战游戏，无需任何外部依赖，直接在浏览器中运行。

## 在线游玩

直接在浏览器中打开 `index.html` 文件即可开始游戏。

## 游戏特性

- **经典玩法**：还原 FC 坦克大战核心体验
- **玩家控制**：使用 WASD 或方向键移动，空格/J 键射击
- **三种敌人类型**：
  - 普通坦克（橙色，1 HP）
  - 装甲坦克（橙红色，2 HP）
  - 重型坦克（红色，3 HP）
- **三种关卡**：难度递增，地图布局各异
- **砖墙/钢墙**：砖墙可被破坏，钢墙坚不可摧
- **基地守护**：保护底部红色基地不被摧毁
- **分数系统**：击毁不同坦克获得不同分数
- **生命系统**：3 条命，被击毁后会在 1 秒后复活
- **音效系统**：使用 Web Audio API 生成复古音效
- **暂停功能**：按 P 键暂停游戏

## 操作说明

| 按键 | 功能 |
|------|------|
| W / ↑ | 向上移动 |
| S / ↓ | 向下移动 |
| A / ← | 向左移动 |
| D / → | 向右移动 |
| 空格 / J | 射击 |
| P | 暂停/继续 |

## 技术栈

- HTML5 Canvas
- 原生 JavaScript（ES6+）
- CSS3
- Web Audio API（音效）

## 本地运行

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tank-battle.git

# 进入目录
cd tank-battle

# 直接用浏览器打开
open index.html
```

或者使用简单的 HTTP 服务器：

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

然后在浏览器中访问 `http://localhost:8080`。

## 游戏截图

![游戏界面](screenshot.png)

## 许可证

MIT License
