# 雪镇点灯夜 · The Night You Lit the Town

一份可以送人的圣诞礼物网页：20 幕点击翻页的 3D 圣诞故事，单文件，双击即玩，无需联网。

## 怎么玩
- 拆开火漆信 →「走进雪镇」→ 每幕点画面里的东西完成小任务 → 点「下一章」。
- 支持 ← / → 键翻页；右上角「目录」可跳回走过的章节；卡住点「帮我…」。
- 全篇藏了 16 个彩蛋，最后一章会结算并给提示。

## 送人前改名字（可选）
用记事本打开 `雪镇点灯夜.html`，搜索 `GIFT =`（在文件开头附近）：
```js
const GIFT = { to: '', from: '一个想让你开心的人' };
```
- `to`：她的名字或昵称，留空显示「今晚的你」
- `from`：你的署名
改完保存，文件发给她（微信传文件即可），手机/电脑浏览器打开就能玩。

## 在线玩（可选）
传到本仓库后，在仓库 Settings → Pages 里开启 GitHub Pages（Deploy from branch / main / root），
之后用手机浏览器打开：`https://xiaolongnv-x.github.io/winter-wonderland/雪镇点灯夜.html`
