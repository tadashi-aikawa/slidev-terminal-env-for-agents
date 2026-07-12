---
title: 複数エージェントを扱うためのターミナル環境
colorSchema: light
canvasWidth: 1280
themeConfig:
  primary: "#3db680"
background: /attachments/cover.png
# chapter-divider レイアウトが表示する章立て
chapters:
  - はじめに
  - "初級編: ターミナル3種の神器"
  - "中〜上級編: エージェントマルチプレクサ"
  - エージェントCLIのお供ツール
  - まとめ
comark: true
layout: cover
# /index.html が必須の環境では /index.html#3 のような形式を許容させる
routerMode: hash
favicon: https://publish-01.obsidian.md/access/35d05cd1bf5cc500e11cc8ba57daaf88/favicon-64.png
---

<div class="inline-block bg-white/80 rounded-2xl px-8 py-6 backdrop-blur-sm">

# 複数エージェントを扱うためのターミナル環境

<span class="text-dimmed">
2026/07/17   Tadashi Aikawa
</span>

</div>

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

# この講演について

7月から Claude Code の利用が始まりました 🎉

- 今後も世間の状況に応じてAgentツールを使い分けていく可能性がある
- どのツールになっても腐らない **ターミナル環境** に投資しよう

<conclusion>

AIエージェントCLIを快適に扱うためのターミナル環境を紹介します

</conclusion>

---

# なぜターミナルなのか?

エージェントCLIの主戦場はターミナル。

- Claude Code / Codex CLI / GitHub Copilot CLI... 主要エージェントは **CLI**
- IDE統合よりも軽く、組み合わせの自由度が高い
- ターミナル力は特定ツールに依存しない **持ち運べるスキル**

<bubble direction="left" image="./attachments/etokichi-shy.webp" image-height="120" name="エトキチ">

本日の内容は基本 **macOS向け** です。Windowsの方はごめんなさい 🙏

</bubble>

---

# 今日紹介するもの

| カテゴリ | ツール | 対象 |
| --- | --- | --- |
| ターミナル | **Ghostty** | 初級者〜 |
| パッケージ管理 | **mise** | 初級者〜 |
| シェルプロンプト | **Starship** | 初級者〜 |
| エージェントマルチプレクサ | **herdr** 🌟 `メイン` | 中〜上級者 |
| diff確認 | **difit** / **hunk** | 中〜上級者 |
| エディタ | **Neovim** | 上級者 |

---
title: Chapter2
layout: chapter-divider
activeChapter: 2
---

---
layout: fact
---

# ターミナル3種の神器

**ターミナル本体** ・ **パッケージ管理** ・ **シェルプロンプト**

まずはこの3つを整えるだけで体験が大きく変わる。

<img src="./public/attachments/tatsuwo-face.jpg" class="h-32 w-32 rounded-full object-cover mx-auto mt-4" />

---
layout: image-right
image: /attachments/ghostty.png
backgroundSize: contain
---

# オススメのターミナル: Ghostty

<https://ghostty.org/>

- **圧倒的な安定感とパフォーマンス**
- シンプルで堅牢。設定1ファイルで乗り換えも簡単
- Terraformなどで有名な Mitchell Hashimoto 氏作
- 後で紹介する herdr と **相性抜群** 🤝

```properties [~/.config/ghostty/config]
theme = catppuccin-mocha
font-size = 16
```

<!-- FIXME: /attachments/ghostty.png にGhosttyの実スクリーンショットを配置(タダシ撮影待ち) -->

---
layout: image-right
image: /attachments/mise-hub.png
backgroundSize: contain
---

# オススメのパッケージ管理ツール: mise

<https://mise.jdx.dev/>

ターミナルではCLIを直接使うことになるので、これが大事。

- エージェント時代はCLIツールが **どんどん増える**
- ランタイムもCLIツールもこれ1つで一元管理
- `mise.toml` で **プロジェクトのツール統一** にも

```console
mise use -g herdr   # グローバルに追加
mise use node@22    # このプロジェクトだけNode.js 22
```

<conclusion>

brew と mise があればほぼ平気

</conclusion>

---

# オススメのシェルプロンプト: Starship

<https://starship.rs/>

- プロンプトに Gitブランチ / 言語バージョン / 直前コマンドの成否 などを表示
- **今どういう状況か** が一目で分かるようになる
- Rust製で高速。設定は `starship.toml` 1ファイル

```console
brew install starship
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
```

<!-- FIXME: ここにStarship適用後のプロンプトの横長スクリーンショットを全幅で配置(タダシ撮影待ち)
<img src="./public/attachments/starship.png" class="rounded shadow" />
-->

---
title: Chapter3
layout: chapter-divider
activeChapter: 3
---

---

# エージェントマルチプレクサとは?

複数のAIエージェントの状態把握と管理を、単一のターミナルで行うためのツール。

- ターミナルマルチプレクサ(tmux / Zellij)の **AIエージェント強化版**
- 複数エージェントを並行で走らせると、こんな悩みが...

<div v-click>

- どのペインのエージェントが **応答待ち** なのか分からない

</div>
<div v-click>

- プロジェクトごとの画面構成を毎回手で作るのが面倒

</div>
<div v-click>

- エージェントの完了に気づけない

</div>

<bubble v-click direction="left" image="./attachments/etokichi-crying.webp" image-height="120" name="エトキチ">

3体も並行で動かしたら、もう誰が何してるか分からないよ〜

</bubble>

---
layout: image-right
image: /attachments/herdr-overview.png
backgroundSize: contain
ratio: 42%
---

# オススメ: herdr

<https://herdr.dev/>

- **ミニマム設定** で主要エージェントCLIに対応(Claude Code / Codex / Copilot)
- ほぼすべての操作が **マウスでできる**
- 描画が安定。**kittyプロトコルで画像も描画可能**(Zellijでは諦めていた)

```console
mise use -g herdr
```

<!-- FIXME: /attachments/herdr-overview.png にherdrの全体スクリーンショットを配置(サイドバー+エージェント稼働状況が写っているもの。タダシ撮影待ち) -->

---
layout: image-left
image: /attachments/herdr-hierarchy.png
backgroundSize: contain
---

# herdrの構成: 3つの階層

- **ワークスペース**: プロジェクト単位。サイドバーで色分け
- **タブ**: 作業単位。エージェント用・シェル用など
- **ペイン**: タブ内の分割。隣にdiffやエディタ

<conclusion>

サイドバーで稼働中/応答待ちが一目瞭然

</conclusion>

---
layout: two-cols-header-ratio
columns: "4:6"
---

# herdr-spreader でワークスペースを瞬時に作成

<https://github.com/yuk1ty/herdr-spreader>

::left::

```yaml [layout.yaml]
workspaces:
  - name: my-project
    tabs:
      - label: agent
        panes:
          - command: claude
      - label: shell
```

::right::

<img src="./public/attachments/herdr-hierarchy.png" class="h-80 mx-auto" />

YAMLで定義して **一発展開**。Zellijのレイアウト機能に相当 💪

---
layout: two-cols-header
---

# なぜ cmux から移行したのか

::left::

## cmux

- AIエージェントと共存する世界観を開いてくれた 🙏
- ただし...
  - cmux自体が **ターミナル** なので、Ghosttyと併用できない
  - 多機能ゆえに、自分には **やや冗長** に感じた

::right::

<div v-click>

## herdr

- ミニマム設定ですぐ使える
- **シンプルさを壊さずに** 必要な分だけカスタマイズできる

</div>

<conclusion>

1週間ほど使ってみて乗り換えを決意

</conclusion>

---

# herdr + Ghostty の相性が神な理由

- 描画が安定しており、ちらつき・ゴースト化に悩まされない
- kittyプロトコル対応同士で **ターミナル内に画像が表示できる**
  - herdr側は `[experimental]` の `kitty_graphics = true` を設定
- どちらもシンプル志向で、設定ファイルはそれぞれ1つだけ

<conclusion>

Ghostty(器)+ herdr(エージェント管理)が現時点の最適解

</conclusion>

---
title: Chapter4
layout: chapter-divider
activeChapter: 4
---

---

# エージェントの成果はdiffで確認する

エージェントに書かせたコードを **人間がどうレビューするか** が生産性の鍵。

- エージェントCLI内蔵のdiff表示は一覧性がイマイチ
- 専用ツールを添えるだけでレビュー体験が激変する

紹介するのは2つ: **difit** と **hunk**

---

# difit: ブラウザでdiffを確認・コメント

<https://github.com/yoshiko-pg/difit>

- ローカルGitの差分を **ブラウザの見やすいビューアー** で確認できる
- GitHubのPRレビュー感覚で **行コメント** も書ける
- **こちらがオススメ**(理由は当日お話しします)

```console
difit          # 最新コミットのdiffをブラウザで開く
difit .        # 未コミットの変更をすべて確認
```

<!-- FIXME: difitがオススメの理由をタダシが発表者ノートに補記(スライド単体で共有された場合に情報が欠落するため) -->

---

# hunk: ターミナル内で完結するdiff viewer TUI

<https://github.com/modem-dev/hunk>

- エージェントと協働可能な **diff viewer TUI**
- ターミナルから出ずにdiffを確認したい人に有益
- LazyGitのdiff pagerにも設定できる(ただしファイル切替のラグが気になり私はdeltaに戻しました)

```console
mise use -g npm:hunkdiff
```

---

# エディタ: Neovim

語ると長くなるのでサクっと 🙏

- エージェントの成果物を **その場ですぐ開いて直せる** エディタがあると強い
- herdrのペインでエージェントの隣にNeovimを置くスタイル
- プラン確認・ログ閲覧・ちょい修正、全部ターミナル内で完結

<conclusion>

エディタは何でもいい。ターミナル内で完結することが大事

</conclusion>

---
title: Chapter5
layout: chapter-divider
activeChapter: 5
---

---

# まとめ

<v-clicks>

- エージェントCLI時代、**ターミナル環境への投資** はツールが変わっても腐らない
- 初級編: **Ghostty**(器)+ **mise**(CLI管理)+ **Starship**(状況把握)
- 中〜上級編: **herdr** で複数エージェントを混乱せずに管理
- お供ツール: **difit**(diffレビュー)/ **hunk**(TUI)/ **Neovim**

</v-clicks>

<conclusion>

まずは Ghostty + mise から始めてみてね

</conclusion>

---
layout: fact
---

# おわり

<img src="./public/attachments/etokichi-thumbsup.webp" class="h-60 mx-auto" />

ご清聴ありがとうございました 🙌

質問・相談はお気軽にどうぞ!
