# Christmas Tree（网页版 · 粉色定制版）

由 GitHub 项目 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree) 的 `tree.py`（Python + Pygame）移植而来。

- 渲染为 WebGL 点精灵（three.js），粒子分布、旋转速度、地面光环、星点、树顶爱心、前景雪花沿用原脚本参数
- 配色改为粉色梦幻：粉白粒子 + 金色点缀 + 粉色散景光斑
- 单文件 `index.html`，无需构建，桌面与手机浏览器直接打开

## 交互

- 打开后点「点击进入」开始，背景音乐渐入（`audio/music.mp3`）
- 点击圣诞树 → 镜头冲进树心 → 从树里穿出，落到一张照片前
- 每张照片有不同入场动画（弹入 / 翻转 / 升起 / 旋转 / 滑入 / 展开 / 放大 / 落下 / 摇摆，按序循环）
- 点击画面、左右箭头或键盘 ← → 看下一张 / 上一张；Esc 回到圣诞树
- 树上状态可拖动旋转、滚轮缩放

## 素材

- `img/01.jpg … 16.jpg`：竖版照片（900×1350，等比压缩）
- `audio/music.mp3`：112kbps 立体声背景音乐
