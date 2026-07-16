---
title: 複数エージェントを扱うためのターミナル環境
colorSchema: light
canvasWidth: 1280
themeConfig:
  primary: "#3db680"
# chapter-divider レイアウトが表示する章立て
chapters:
  - はじめに
  - "初級編: ターミナル3種の神器"
  - "中〜上級編: エージェントマルチプレクサ"
  - エージェントCLIの相棒
  - まとめ
comark: true
layout: cover
# デフォルトのクリックアニメーション
clickAnimation: fade-in
# /index.html が必須の環境では /index.html#3 のような形式を許容させる
routerMode: hash
class: simple-cover
favicon: https://publish-01.obsidian.md/access/35d05cd1bf5cc500e11cc8ba57daaf88/favicon-64.png
---

# 複数エージェントを扱うための<br>ターミナル環境

<span class="text-dimmed">
2026/07/17   Tadashi Aikawa
</span>

---
title: Agenda
layout: chapter-divider
---

---
title: Chapter1
layout: chapter-divider
activeChapter: 1
---

---

# なぜターミナル？

- **コーディングエージェント** はCLIがメインだから
- 高速・シンプルであり、カスタマイズ性も高いから
- AIなしの作業でも **ほぼすべてのこと** に使えるから

<Callout type="warning" title="注意" class="mt-16">
本スライドの内容は  で動作確認した内容になります。

Windowsの場合は動作しない/サポートされていない場合があります。
</Callout>

---

# 私のターミナル歴

| 年             | OS             | ターミナル       | マルチプレクサ |
| -------------- | -------------- | ---------------- | -------------- |
| 201? ~ 2017    | Windows        | Poderosa         | -              |
| 2017 ~ 2020    | Windows        | cmder            | -              |
| 2018 ~ 2020    | Ubuntu         | WSL Terminal     | tmux           |
| 2020 ~ 2024    | Windows/Ubuntu | Windows Terminal | -              |
| 2025 ~ 2026    | macOS          | Ghostty          | -              |
| 2026 ~ 2026/06 | macOS          | cmux             | Zellij         |
| 2026/06 ~      | macOS          | Ghostty          | herdr/Zellij   |

---

# 私のターミナル歴

| 年             | OS             | ターミナル       | マルチプレクサ |
| -------------- | -------------- | ---------------- | -------------- |
| 201? ~ 2017    | Windows        | Poderosa         | -              |
| 2017 ~ 2020    | Windows        | cmder            | -              |
| 2018 ~ 2020    | Ubuntu         | WSL Terminal     | tmux           |
| 2020 ~ 2024    | Windows/Ubuntu | Windows Terminal | -              |
| 2025 ~ 2026    | macOS          | Ghostty          | -              |
| 2026 ~ 2026/06 | macOS          | cmux             | Zellij         |
| 2026/06 ~      | macOS          | _Ghostty_        | _herdr_/Zellij |

---
title: Chapter2
layout: chapter-divider
activeChapter: 2
---

---
layout: center
---

<img src="./public/attachments/init-terminal.webp" class="border-4" />

---
layout: image
image: /attachments/are-you-ok.webp
---

<div v-click class="slide-conclusion-overlay"></div>

<div v-after v-drag="[554,47,688,92]" class="text-white text-[175%] font-bold relative z-101">そんな装備で大丈夫か？</div>

---
layout: fact
---

# ターミナル3種の神器

**⚔️ターミナル本体** ・ **🛡️パッケージ管理** ・ **👓シェルプロンプト**

ターミナルが _苦手な人ほど_ 装備を整えましょう！

---
layout: fact
---

# 『Ghostty』

**圧倒的な安定感とパフォーマンス**

<refer>

[Ghostty](https://ghostty.org/)

</refer>

---
layout: iframe-refer
url: https://ghostty.org/
refer-text: Ghostty
scale: 1 # default
---

---
layout: fact
---

# 『mise』

**グローバル・プロジェクトのパッケージをラクラク管理**

<refer>

[Home | mise-en-place](https://mise.en.dev/)

</refer>

---
layout: iframe-refer
url: https://mise.en.dev/
refer-text: "Home | mise-en-place"
scale: 1 # default
---

---

# グローバルのツール管理

```bash
# Node.js の v24.a.b を使う. なければインストール
mise use -g node@24
# Python の v3.13.a を使う. なければインストール
mise use -g python@3.13

# TypeScript を使う. なければインストール (npm連携)
mise use -g npm:typescript

# node を最新バージョンへアップデート
mise up node
```

---

# mise.toml

プロジェクトに `mise.toml` を書くことで、開発/実行ツールを強制できる。

```toml [mise.toml]
min_version = "2026.6.13" # mise本体バージョンがこれより前だとエラー

[tools]
node = "24"       # Node.js 24.a.b ならOK
python = "3.13.2" # Python 3.13.2 じゃないとダメ
```

<div v-click>

一度 `mise install` すれば、そのディレクトリでは常に皆が同じ環境になる。

<Bubble image="./attachments/etokichi-thumbsup.webp" imageHeight="220" direction="left">

miseのバージョン `2026.6.6` 以上なら  
`mise trust` しなくてもよくなったんだよ！

</Bubble>

</div>

---
layout: fact
---

# 『Starship』

**最小限の設定で高速/華やかなプロンプトを**

<refer>

[Starship](https://starship.rs/)

</refer>

---
layout: iframe-refer
url: https://starship.rs/
refer-text: "Starship"
scale: 1 # default
---

---
layout: fact
---

# まとめると

---
layout: fact
transition: fade
---

# ターミナル3種の神器

**⚔️ターミナル本体** ・ **🛡️パッケージ管理** ・ **👓シェルプロンプト**

---
layout: fact
---

# ターミナル3種の神器

**⚔️Ghostty** ・ **🛡️mise** ・ **👓Starship**

---
title: Chapter3
layout: chapter-divider
activeChapter: 3
---

---
layout: image
image: /attachments/etokichi-panic.webp
---

<div v-click class="slide-conclusion-overlay"></div>

<div v-after v-drag="[62,118,887,48]" class="text-white text-5xl font-bold relative z-101">どのペインが『人間待ち』か分からない</div>

<div v-click v-drag="[171,271,936,48]" class="text-white text-5xl font-bold relative z-101">どのペインが『完了』したのか分からない</div>

<div v-click v-drag="[220,455,1032,48]" class="text-white text-5xl font-bold relative z-101">何体エージェントが動いているのか分からない</div>

---
layout: fact
---

# エージェントマルチプレクサ

『複数のAIエージェント管理』をターミナルで行うためのツール

👉 _ターミナルを選ばず利用できる_

---
layout: fact
---

# herdr

エージェントマルチプレクサの代表格

---
layout: image
image: /attachments/ghostty.webp
---

---
layout: image
image: /attachments/herdr-ex1.webp
---

<Spotlight v-drag="[4,27,167,346]" v-click=[1,2] class="w-128 h-64" />
<Spotlight v-drag="[169,21,1097,697]" v-click=[2,3] class="w-128 h-64" />
<Spotlight v-drag="[175,51,1092,659]" v-click=[3,4] class="w-128 h-64" />
<Spotlight v-drag="[175,51,1091,413]" v-click=[4,5] class="w-128 h-64" />
<Spotlight v-drag="[175,478,1091,277]" v-click=[5,6] class="w-128 h-64" />

<Spotlight v-drag="[-15,373,188,347]" v-click=[6,7] class="w-128 h-64" />
<Spotlight v-drag="[4,27,169,528]" v-click=[7,8] class="w-128 h-64" />

---

# herdrの良いところ

<v-clicks>

- _builtinで_ Claude Code / Codex CLI / GitHub Copilot に対応
- ワークスペースとエージェント、**どちらの視点からでも** 操作・確認できる
- ほぼすべての操作が **マウスでもできる**
- 描画が安定しており、**kittyプロトコルの画像表示にも対応**
- macOS、Linux、Windows(ベータ) すべてサポート
- UIがシンプルでクール
- _無駄に機能を追加せず、本質に集中する開発ポリシー_

</v-clicks>

---
layout: fact
---

# DEMO

---

# 設定

```toml [~/.config/herdr/config.toml] {1-|1-3|5-10|11-13|14-16|17-18}{maxHeight:'90%', lines: true}
[ui]
prompt_new_tab_name = false
show_agent_labels_on_pane_borders = true

[ui.sidebar.agents]
row_gap = 1

[ui.sidebar.spaces]
row_gap = 1

[ui.toast]
delivery = "terminal"

[experimental]
kitty_graphics = true

[keys]
prefix = "ctrl+shift+/"
```

---
title: Chapter4
layout: chapter-divider
activeChapter: 4
---

---
layout: fact
---

# Q: エージェント時代に最も大切なものは？

①Neovim　
②diff　
③トークン　
④リセット予知能力

---
layout: fact
---

# Q: エージェント時代に最も大切なものは？

~~①Neovim~~　
*②diff*　
~~③トークン~~　
~~④リセット予知能力~~

---

# なぜdiffが大切なのか？

<v-clicks>

- エージェントの成果は **diff(差分)** という形で確認する
- つまり、**『diffの確認に対する速度・正確さ』** が生産性を左右する
- 一方、エージェントCLI内蔵のdiff表示はあまり見やすくない
- そんな貴方に **difit** と **hunk**

</v-clicks>

---
layout: iframe-refer
url: https://yoshiko-pg.github.io/difit/
refer-text: difit - Local code review tool
scale: 1 # default
---

---
layout: iframe-refer
url: https://www.hunk.dev/
refer-text: hunk — review-first terminal diff viewer
scale: 1 # default
---

---
title: Chapter5
layout: chapter-divider
activeChapter: 5
---

---
layout: image
image: /attachments/are-you-ok.webp
---

<div v-click class="slide-conclusion-overlay"></div>

<div v-after v-drag="[554,47,688,92]" class="text-white text-[175%] font-bold relative z-101">そんな装備で大丈夫か？</div>

<div v-click v-drag="[102,457,1210,184]" class="text-white text-[175%] font-bold relative z-101">
  <div>Ghostty, mise, Starship</div>
  <div>herdr, difitで頼む</div>
</div>

---
layout: fact
---

# おわり

<img src="./public/attachments/etokichi-thumbsup.webp" class="h-60 mx-auto" />

ご清聴ありがとうございました 🙌
