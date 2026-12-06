# 🎄 Christmas Tree v17.6

一棵**可交互的 3D 粒子圣诞树** —— 纯前端、单文件、零依赖、可直接静态托管。

**在线体验：<https://01toukui.github.io/christmas-tree-v17.6/>**

![preview](preview.png)

## 交互方式

| 操作 | 效果 |
| --- | --- |
| 拖动 / 手指滑动 | 旋转视角（带惯性） |
| 滚轮 / 双指捏合 | 缩放 |
| 点击画面 | 点亮一簇火花 |
| 配色 | 经典 / 冰蓝 / 霓虹 三套配色 |
| 雪 / 自转 | 开关飘雪、开关自动旋转 |
| 许愿 ✨ | 树梢绽放烟花并送达愿望 |
| 音效 | 开启后点击有铃声（Web Audio 合成，无需音频文件） |

## 实现要点

- Canvas 2D 手写 3D 投影：约 2800 个粒子按深度排序后绘制，锥面面积加权分布让树脚更密。
- 针叶 / 彩灯 / 螺旋花环 / 玻璃彩球分层渲染，`lighter` 叠加出光感，精灵图预渲染保证 60fps。
- 星顶、雪花、火花全部为程序化生成，**没有任何外部资源与 CDN 依赖**，断网也能正常打开。

## 本地预览

直接双击 `index.html`，或：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

1. 把本目录文件推送到仓库默认分支（`main`）。
2. 仓库 **Settings → Pages → Build and deployment**，Source 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`。
3. 等待约 1 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`。

## License

MIT