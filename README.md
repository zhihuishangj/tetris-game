# 🎮 俄罗斯方块游戏

一个使用原生HTML、CSS和JavaScript开发的经典俄罗斯方块游戏。

![Tetris Game](https://img.shields.io/badge/Game-Tetris-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🎯 游戏特点

- 🎨 精美的渐变UI设计
- 🎮 完整的游戏功能（旋转、移动、消行）
- 📊 实时分数、等级和消行统计
- 👁️ 下一个方块预览
- 🎯 落点投影提示
- ⚡ 随等级递增的游戏速度
- 📱 响应式设计，支持移动设备

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| ← → | 左右移动方块 |
| ↓ | 加速下落 |
| ↑ | 旋转方块 |
| 空格 | 直接落到底部 |
| P | 暂停/继续游戏 |

## 🎯 游戏规则

1. 使用方向键控制方块的移动和旋转
2. 当一行被填满时会自动消除
3. 消除的行数越多，得分越高
4. 每消除10行升一级，速度加快
5. 方块堆积到顶部时游戏结束

## 📦 如何运行

### 方法一：直接打开
双击 `tetris.html` 文件即可在浏览器中运行游戏。

### 方法二：使用本地服务器
```bash
# 使用Python
python -m http.server 8000

# 使用Node.js
npx serve

# 使用PHP
php -S localhost:8000
```
然后访问 `http://localhost:8000/tetris.html`

## 🏆 计分系统

- 消除1行：100 × 当前等级
- 消除2行：300 × 当前等级
- 消除3行：500 × 当前等级
- 消除4行：800 × 当前等级
- 软降（按↓）：每格+1分
- 硬降（按空格）：每格+2分

## 🛠️ 技术栈

- **HTML5** - 游戏结构
- **CSS3** - 样式和动画
- **JavaScript** - 游戏逻辑
- **Canvas API** - 游戏渲染

## 📝 开发说明

游戏使用Canvas API进行渲染，所有代码都在单个HTML文件中，包括：
- 游戏逻辑（方块生成、移动、旋转、碰撞检测）
- 渲染系统（画布绘制、动画效果）
- UI交互（键盘控制、按钮事件）

## 🎨 方块类型

游戏包含经典的7种俄罗斯方块：

- **I型** - 青色
- **O型** - 黄色
- **T型** - 紫色
- **S型** - 绿色
- **Z型** - 红色
- **J型** - 蓝色
- **L型** - 橙色

## 📄 许可证

MIT License - 可自由使用、修改和分发

## 🤝 贡献

欢迎提交Issue和Pull Request！

---

🎮 享受游戏！如果喜欢请给个⭐️
