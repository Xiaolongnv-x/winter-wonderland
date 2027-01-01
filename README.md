# Winter Wonderland

一份可以被打开、探索、互动、发现惊喜的数字冬日礼物。

**在线看：** https://xiaolongnv-x.github.io/winter-wonderland/

---

## 是什么

一个单文件的互动网页：20 章、3D 场景、任务与收藏册。
点击进入 -> 拖动旋转 -> 一章一章往下走 -> 最后一份祝福。

- 单文件：`index.html`（**5.7 MB**，内嵌 three.js，不依赖网络）
- 不用装任何东西，浏览器打开就行
- 本地预览：双击 `index.html`

---

## 里面装了什么

| 部分 | 说明 |
|---|---|
| `index.html` | 全部内容：页面、样式、20 章数据、3D 场景、任务、收藏册 |
| three.js 0.180.0 | 内嵌（原本走 CDN，现在写在文件里） |
| OrbitControls | 内嵌（拖动旋转 3D 场景用） |
| 字体 | 已去掉 Google Fonts 外链，改用系统字体 |

> 注：文件里只有一处 `http://www.w3.org/2000/svg`（SVG 命名空间，不是网络请求）。

---

## 更新流程（改完重新发布）

```
① 改 index.html（用编辑器打开，改文字/样式/章节数据）
② 在仓库文件夹里：
      git add -A
      git commit -m "改了什么"
      git push
③ GitHub Actions 自动跑（约 1 分钟）
   → Settings → Pages → 看到 “Your site is live” 就是好了
④ 打开 https://xiaolongnv-x.github.io/winter-wonderland/ 看效果
```

**自动部署靠这个文件：** `.github/workflows/pages.yml`
（push 到 `main` 就自动部署；也可以在 Actions 页面手动点 “Run workflow”）

---

## 部署配置（已经做好的）

- 仓库：`Xiaolongnv-x/winter-wonderland`（public）
- Pages：Source = **GitHub Actions**
- 每次 push 到 `main` → 自动发布

---

## 想发给别人

给这个链接就行：

```
https://xiaolongnv-x.github.io/winter-wonderland/
```

微信/QQ 里点开：如果被拦，选「用浏览器打开」。
手机能跑，但 5.7 MB 首次加载要几秒；电脑最稳。

---

## 本地开发小贴士

- 双击 `index.html` 就能看（不用起服务器）
- 想改字：搜对应中文句子直接改
- 想换 three.js 版本：见 `index.html` 里的 `importmap`（目前是 0.180.0，内嵌为 data:URL）
- 喜欢离线版：直接把这个 `index.html` 发出去也行

---

## 版本

- v1.0 — 2027-01-01：单文件离线版 + GitHub Pages 自动部署
- 上一版：`christmas-wonderland`（6 幕，模块化，桌面）
