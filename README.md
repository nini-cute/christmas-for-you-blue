# Christmas for You · 给特别的你

一棵完全由 HTML、CSS 和 JavaScript 生成的冰蓝色粒子圣诞树。

蓝色流星划过深色夜空后，16,200 颗粒子逐渐汇聚成树，螺旋灯带沿树身点亮，树顶爱心伴随星芒出现，并写上「TO：於罗鹏」。树上还挂着一张「不生气券」卡片，点开后可以领取，签发人是 nini。

**原版在线预览**：<https://daidaixiong-1.github.io/christmas-for-you/>（手机可看，电脑横屏效果最完整）

**本改造版在线地址**：<https://nini-cute.github.io/christmas-for-you-blue/>

> 本目录是「冰蓝主题 + 树上不生气券」的本地改造版，直接打开本目录的 `index.html` 即可体验。

![冰蓝版预览](preview-blue.png)

![不生气券预览](preview-coupon.png)

## ✨ 效果亮点

- 冰蓝流星拖尾与落地光圈
- 16,200 颗树身粒子实时绘制
- 环绕树身的星尘、雪花与闪烁光点
- 螺旋灯带逐层点亮
- 树顶爱心与粒子绽放效果
- 祝福文字淡入展示
- 树上挂着一张「不生气券」卡片，点开可领取；支持 Esc、点击空白处或「收下啦」关闭
- 支持暂停、继续和重播
- 建议使用电脑浏览器横屏观看，画面更完整
- 单个 `index.html` 即可运行：无图片、无视频、无第三方 JavaScript 库
- 中文字体以子集形式内嵌在 HTML 里，页面不会发起任何外部网络请求，断网也能完整播放

## 🚀 使用方法

### 下载到电脑

1. 点击仓库右上角的 **Code**。
2. 选择 **Download ZIP**。
3. 解压后直接双击 `index.html`。
4. 浏览器会离线播放动画，不需要安装软件，也不需要联网。

也可以使用 Git 克隆：

```bash
git clone https://github.com/daidaixiong-1/christmas-for-you.git
```

### 发布到线上

原仓库已启用 GitHub Pages（上方「原版在线预览」）。想发布自己的改造副本时，把 `index.html` 上传到任意静态托管（GitHub Pages、Cloudflare Pages、Vercel 等）即可，无需构建步骤。

## ✍️ 改成专属姓名

当前版本的收件人是「於罗鹏」。打开 `index.html`，搜索：

```text
TO：於罗鹏
```

把它替换成想写的称呼，例如：

```text
TO：呆呆熊
```

## 🎨 自定义内容

所有内容都在 `index.html` 中：

- 当前版本已按需求删除原先的两句祝福语；如需恢复，可加在 `id="dedication"` 的 strong 标签后面
- 修改粒子数量：搜索 `length: 16200`
- 修改主色：搜索 `#9ad5ff`、`#d7efff`、`#53b4ff`
- 修改夜空背景：搜索 `#030814`
- 修改动画时长：搜索 `const finish = 13`
- 修改不生气券文案：搜索 `不生气券`、`一次不生气` 或 `签发人：nini`
- 调整树上挂卡的位置：搜索 `layoutCoupon` 里的 `.52`（桌面）与 `.60`（手机）

粒子数量越多，画面越密集，同时对设备性能的要求也会更高。

> 如果改动的祝福文字里出现新的汉字，内嵌字体可能缺少对应字形，浏览器会自动回退到系统宋体；想保持字体一致，可重新生成一份包含新文字的字体子集，替换 `@font-face` 中的 base64。

## 🧩 实现方式

项目使用原生 Canvas 2D API 绘制动画。粒子的位置、亮度和旋转角度根据时间实时计算，流星、成树、灯带和爱心按照时间轴依次出现。页面不引用任何外部资源，字体以 base64 形式内嵌，因此下载后可以完整离线运行。

## 📁 项目结构

```text
christmas-for-you/
├── index.html                      # 页面、样式、粒子动画和祝福文字
├── README.md                       # 项目介绍与使用说明
├── LICENSE                         # MIT 许可
└── LICENSE-OFL-NotoSerifSC.txt     # 内嵌字体所用许可证
```

## 📄 许可

- 本项目代码以 [MIT License](./LICENSE) 开源，可自由复制、修改、分发，保留版权声明即可。
- 页面内嵌的中文字体为 Noto Serif SC 的子集，遵循 [SIL Open Font License 1.1](./LICENSE-OFL-NotoSerifSC.txt)，版权归原作者所有。

## 💝 送给特别的你

愿这棵由代码点亮的圣诞树，为你喜欢的人留下一份独特的圣诞惊喜。
