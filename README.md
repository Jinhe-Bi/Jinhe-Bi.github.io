# Jinhe Bi Academic Homepage

这是一个适合 GitHub Pages 的轻量学术主页模板。它是纯静态站点，不需要 Ruby、Hugo、Node 或付费服务，上传到 GitHub Pages 后即可访问。

## 为什么用这个方案

- 免费稳定：GitHub Pages 原生支持静态文件。
- 维护简单：主要改 `index.html` 和 `assets/css/styles.css`。
- 风格克制：温暖纸色、清晰排版、低噪声布局，接近 Anthropic / Claude 的审美方向，但不是复制品牌视觉。
- 适合科研主页：第一屏展示本人、研究关键词、头像和学术链接，后续是 research / experience / publications / visitors / contact。

## 本地预览

在当前目录运行：

```bash
cd /Users/jinhe/Desktop/HomePage
python3 -m http.server 8000 --bind 127.0.0.1
```

然后打开：

```text
http://127.0.0.1:8000
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库。
   - 个人主页推荐命名为 `你的用户名.github.io`。
   - 项目主页可以使用任意仓库名。
2. 把本目录所有文件上传或 push 到仓库。
3. 进入仓库 `Settings -> Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 GitHub Actions / Pages 构建完成。

## 常用修改位置

- 头像：替换 `assets/img/profile.jpeg`。
- Logo：替换或新增 `icons/` 目录里的图片，页面当前使用 `LMU_Muenchen_Logo.svg.png`、`Huawei_Standard_logo.svg.png`、`NUS.png`、`TJU_logo.png`、`Google_Scholar_logo.svg.png` 和 `linkedin.webp`。
- 标题和个人简介：修改 `index.html` 顶部 hero 区域。
- 研究方向：修改 `#research` 区域的三个 `research-item`。
- 经历和教育：修改 `#experience` 区域的 `experience-card`。
- 论文：复制 `publication` 区块并替换标题、作者、年份和链接。
- 访客地图：当前使用 Flag Counter 的 live map embed，计数器 ID 为 `rGmx`，统计页为 `https://info.flagcounter.com/rGmx`。
- 邮箱：当前使用 CV 中的 `Jinhe.bi@campus.lmu.de`。
- 颜色和字体：修改 `assets/css/styles.css` 中的 `:root` 变量。


## 资料来源说明

当前页面使用了你提供的 Google Scholar 和 LinkedIn 链接，并结合了本目录中的 `CV.pdf`。公开抓取时，Google Scholar 个人页和 LinkedIn 内容不稳定可读，因此个人经历、邮箱、研究兴趣、grant 和奖项主要来自 `CV.pdf`。

已加入并能公开检索到链接的论文包括：

- LLaVA Steering: Visual Instruction Tuning with 500x Fewer Parameters through Modality Linear Representation-Steering, arXiv:2412.12359.
- PRISM: Self-Pruning Intrinsic Selection Method for Training-Free Multimodal Data Selection, arXiv:2502.12119.
- EchoRL: Reinforcement Learning via Rollout Echoing, arXiv:2605.31228.

如果你补充项目主页、GitHub、ORCID 或更多论文链接，可以直接加入页面。
