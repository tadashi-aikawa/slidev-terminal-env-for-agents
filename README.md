# 複数エージェントを扱うためのターミナル環境

2026/07/17 の社内登壇「複数エージェントを扱うためのターミナル環境」のスライド。

公開URL: https://tadashi-aikawa.github.io/slidev-terminal-env-for-agents/

[slidev-sandbox](https://github.com/tadashi-aikawa/slidev-sandbox) をテンプレートとして作成。

## 開発コマンド

### インストール

```bash
bun ci
```

### 起動

```bash
bun dev
```

http://localhost:3030 にアクセス。

### ビルド

```bash
bun run build
```

確認は

```bash
bun vite preview
```

## デプロイ

mainにpushすればGitHub Actionsで自動デプロイされる(`Settings` → `Pages` → `Source` を `GitHub Actions` に設定しておくこと)。
