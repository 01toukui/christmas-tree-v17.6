# 🎄 Merry Christmas · To Zhang Jiarui

一棵**冰晶白雪圣诞树**，青蓝色调，层叠蓬松的枝叶、树梢星光、底部垂落的光帘，右侧手写体祝福。
纯前端单文件实现，零外部依赖（字体已内嵌），可直接静态托管。

**在线体验：<https://01toukui.github.io/christmas-tree-v17.6/>**

![preview](preview.png)

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动 / 手指滑动 | 旋转视角（带惯性） |
| 滚轮 / 双指捏合 | 缩放 |
| 点击画面 | 点亮一簇冰晶火花 |
| 雪 | 开关飘雪 |
| 自转 | 开关自动旋转 |
| 许愿 | 树梢绽放烟花 |
| 存图 | 导出当前画面为 PNG，可直接发微信 |

## 实现要点

- Canvas 2D 手写 3D 投影，约 6 千粒子：冰羽、轮廓亮边、暖白光环、底部光帘、星芒分层排序绘制。
- 层叠裙摆由分段半径函数 + 角向起伏生成，模拟一簇簇枝叶的蓬松边缘。
- 辉光用「降采样 → blur → 回合成」一次性成本实现，避免逐粒子模糊。
- 背景星云、繁星、雪、火花全部程序化生成；字体以 base64 内嵌，**无任何网络请求**。

## 本地预览

直接双击 `index.html`，或：

```bash
python -m http.server 8000
```

## 部署

GitHub Pages：仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。

## License

MIT
