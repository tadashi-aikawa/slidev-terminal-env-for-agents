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
  - エージェントCLIのお供ツール
  - まとめ
comark: true
layout: cover
# /index.html が必須の環境では /index.html#3 のような形式を許容させる
routerMode: hash
favicon: https://publish-01.obsidian.md/access/35d05cd1bf5cc500e11cc8ba57daaf88/favicon-64.png
---

# 複数エージェントを扱うためのターミナル環境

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

<space />

⚠️ 本日の内容は基本 **macOS向け** です。Windowsではサポートしていない話があります 🙏

---

# 今日紹介するもの

| カテゴリ | ツール | 対象 |
| --- | --- | --- |
| ターミナル | **Ghostty** | 初級者〜 |
| パッケージ管理 | **mise** | 初級者〜 |
| シェルプロンプト | **Starship** | 初級者〜 |
| エージェントマルチプレクサ | **herdr** `メイン` | 中〜上級者 |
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

---

# オススメのターミナル: Ghostty

<https://ghostty.org/>

- **圧倒的な安定感とパフォーマンス**
- シンプルで堅牢。設定ファイルも1ファイルでミニマム
- Terraformなどで有名な Mitchell Hashimoto 氏作
- 後で紹介する **herdr との組み合わせは相性神** 🤝

```properties [~/.config/ghostty/config]
theme = catppuccin-mocha
font-family = "UDEV Gothic 35NFLG"
font-size = 16
```

<!-- FIXME: Ghosttyのスクリーンショットがあるとより良い -->

---

# オススメのパッケージ管理ツール: mise

<https://mise.jdx.dev/>

ターミナルではCLIを直接使うことになるので、これが大事。

- エージェント時代はCLIツールが **どんどん増える** → 一元管理したい
- ランタイム(Node.js / Go / Python...)もCLIツールもこれ1つ
- `mise.toml` で **プロジェクトのツール統一** にも使える

```console
mise use -g herdr        # グローバルにインストール
mise use node@22         # このプロジェクトだけNode.js 22
```

<conclusion>

brew と mise があればほぼ平気

</conclusion>

---

# オススメのシェルプロンプト: Starship

<https://starship.rs/>

- プロンプトに Gitブランチ / 言語バージョン / 実行結果 などを表示
- **今どういう状況か** が一目で分かるようになる
- Rust製で高速。設定は `starship.toml` 1ファイル

```console
brew install starship
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
```

<!-- FIXME: Starship適用後のプロンプトのスクリーンショット -->

---
title: Chapter3
layout: chapter-divider
activeChapter: 3
---

---

# エージェントマルチプレクサとは?

複数のAIエージェントの状態・管理を単一のターミナルで行うマルチプレクサ。

- ターミナルマルチプレクサ(tmux / Zellij)の **AIエージェント強化版**
- 複数エージェントを並行で走らせると、こんな悩みが...
  - どのペインのエージェントが **応答待ち** なのか分からない
  - プロジェクトごとの画面構成を毎回手で作るのが面倒
  - エージェントの完了に気づけない

---

# オススメのエージェントマルチプレクサ: herdr

<https://herdr.dev/>

- **ミニマム設定** で Claude Code / Codex CLI / GitHub Copilot CLI が使える
- ほぼすべての操作を **マウスでできる**(キーマップ設定も可能)
- 描画が安定。**kittyプロトコルで画像も描画可能**(Zellijから移行する決め手)
- **ワークスペース > タブ > ペイン** の構成 + エージェントごとの状況把握が神

```console
mise use -g herdr
```

<!-- FIXME: herdrの全体スクリーンショット(サイドバー+エージェント稼働状況が写っているもの) -->

---

# herdrの構成: ワークスペース > タブ > ペイン

- **ワークスペース**: プロジェクト単位。サイドバーで一覧・色分けできる
- **タブ**: 作業単位。エージェント用・シェル用など
- **ペイン**: タブ内の分割。エージェントの隣にプレビューやdiffを並べる

サイドバーを見れば **どのエージェントが稼働中/応答待ちか** が一目瞭然。

<!-- FIXME: サイドバーのステータス表示が分かるスクリーンショット -->

---

# herdr-spreader でワークスペースを瞬時に作成

<https://github.com/yuk1ty/herdr-spreader>

ワークスペース・タブ・ペイン・コマンドを **YAMLで定義して一発展開**。

```yaml [layout.yaml]
workspaces:
  - name: my-project
    tabs:
      - label: agent
        panes:
          - command: claude
      - label: shell
```

Zellijのレイアウト機能に相当するものが herdr でも使える 💪

---
layout: two-cols-header
---

# なぜ cmux から移行したのか

::left::

## cmux

- AIエージェントと共存する世界観を開いてくれた 🙏
- ただし...
  - 導入のハードルが高い
  - **機能過多** で把握しきれない

::right::

## herdr

- ミニマム設定ですぐ使える
- **シンプルさを壊さずに** 必要な分だけカスタマイズできる
- 1週間並行利用して乗り換えを決意

---

# herdr + Ghostty の相性が神な理由

- 描画が安定しており、ちらつき・ゴースト化に悩まされない
- kittyプロトコル対応同士で **ターミナル内に画像が表示できる**
- どちらもシンプル志向。設定の二重管理にならない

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

---

# hunk: ターミナル内で完結するdiff viewer TUI

<https://github.com/modem-dev/hunk>

- エージェントと協働可能な **diff viewer TUI**
- ターミナルから出ずにdiffを確認したい人に有益
- LazyGitのdiff pagerとしても使える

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

- エージェントCLI時代、**ターミナル環境への投資** はツールが変わっても腐らない
- 初級編: **Ghostty**(器)+ **mise**(CLI管理)+ **Starship**(状況把握)
- 中〜上級編: **herdr** で複数エージェントを混乱せずに管理
  - **herdr-spreader** でワークスペースを瞬時に展開
- お供ツール: **difit**(diffレビュー)/ **hunk**(TUI)/ **Neovim**

<conclusion>

まずは Ghostty + mise から始めてみてね

</conclusion>

---
layout: fact
---

# おわり

ご清聴ありがとうございました 🙌

質問・相談はお気軽にどうぞ!
