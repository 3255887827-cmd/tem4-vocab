# 专四高频词汇 · 点读 / 默写 / 听写 / 精读

一个专四（TEM-4）词汇学习项目，包含**单文件网页版**和**原生微信小程序**：692 个高频词、28 个小组、10 篇「每周三组精读」短文。

## 网页版

在线访问：<https://3255887827-cmd.github.io/tem4-vocab/>

- **点读**：按组浏览单词，发音支持英美音切换、语速调节；可连续朗读整组。
- **默写**：可多选小组/错题本，完整流程＝两轮三遍（中→英 3 遍 + 英→中 3 遍），答错自动进错题本。
- **听写**：任选 1–5 个小组（也可用错题本），每轮随机抽 15 个，优先抽未听写过的词，直到覆盖全部选中范围。
- **错题本**：按错误次数排序，支持用错题继续听写或默写。
- **精读（新增）**：10 周 / 39 个回译句 / 692 个目标词；含短文、逐段译文、固定搭配、语法精讲、分组词汇表、回译自测。10 篇短文按 28 个 Group 串联，词表与 692 词词库一致。
- **进度**：掌握数、听写覆盖、错题、精读已读和回译记录全部保存在浏览器 `localStorage`。

`index.html` 仍是一个自包含静态文件（无构建步骤、无后端），直接把仓库的 GitHub Pages 指向 `main` 分支根目录即可。

### 精读模块

- 短文按周排列：第 1–9 周各覆盖 3 个 Group，第 10 周覆盖 Group 28。
- 文中目标词加粗，点击任意加粗词听发音；可逐段或全部显示中文译文。
- 分为 `文章 / 搭配 / 语法 / 词汇 / 回译` 五个分页。
- 网页版使用浏览器 `speechSynthesis` 朗读整篇短文；单词和搭配使用有道词典音频，失败时回退到浏览器合成音。
- 阅读记录包含「已读短文」和「回译完成」两类。
- 修正了旧版把 Group 4 当作「错题本」特殊范围、导致 Group 4 无法单独练习的问题：错题本现在使用独立范围标识。

## 微信小程序

原生小程序源码在 [`miniprogram/`](miniprogram/)，说明见 [`miniprogram/README.md`](miniprogram/README.md)。也可以直接下载打包好的 [`tem4-vocab-miniprogram.zip`](https://3255887827-cmd.github.io/tem4-vocab/tem4-vocab-miniprogram.zip)（上传到 GitHub Pages 后生效）。

### 导入

1. 打开微信开发者工具，选择「导入项目」。
2. 项目目录选择 `miniprogram/`（如果下载了 zip，先解压）。
3. `project.config.json` 中 AppID 为 `touristappid`，可在游客模式下预览；发布前替换成自己的小程序 AppID。
4. 编译运行。

### 功能

- 底部 5 个入口：**首页 / 精读 / 点读 / 默写 / 听写**；微信限制 tabBar 最多 5 项，**错题本从首页进入**。
- 精读页包含文章、逐段译文、搭配、语法、分组词汇、回译自测；支持点词发音。
- 统计、设置、28 组进度、默写/听写设置与网页版保持一致。
- 朗读单词依赖 `https://dict.youdao.com/dictvoice`；在开发者工具中可关闭域名校验，正式发布时如真机没有声音，请把该域名加入小程序后台的 `downloadFile 合法域名`。
- 小程序没有浏览器 `speechSynthesis`，因此**不支持整篇短文语音朗读**；文中加粗目标词、搭配和词汇表都可点读。

## 数据来源与重新生成

精读 Markdown 原文件保存在 `专四精读内容（网页集成版）.md`。词库来自网页版 `RAW` 数组（692 词）。

```bash
python parse_reading.py      # Markdown -> reading.json
python build_reading.py      # 把精读数据/CSS/JS 注入 index.html
python build_miniprogram.py  # 生成小程序 data/reading.js 与 data/words.js
```

- `web/reading.css` 和 `web/reading.js` 是精读模块的样式/交互源码；`build_reading.py` 会把它们注入 `index.html` 的标记之间，二次修改后重新运行即可。
- 小程序数据同样由 `build_miniprogram.py` 从同一份 `reading.json` 生成，保证网页和小程序词表一致。

## 说明

- 网页发音使用有道词典音频，失败时回退 Web Speech API；不同系统的音色略有差异。
- 学习数据只存在本机：网页用 `localStorage`，小程序用 `wx.setStorageSync`，换设备/清缓存会丢失。
- 网页音标优先取自 dictionaryapi.dev，失败时回退有道词典接口；小程序版不展示音标。
- 精读短文由 AI 辅助生成并经过 OCR 校对整理，供个人学习使用。

## 许可

词表与界面由原作者通过 AI 生成，发布者仅做去水印、静态化与功能扩展，供个人学习使用。
