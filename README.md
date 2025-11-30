# Kiro CLI Auto Fix GitHub Actions

このリポジトリには、GitHub IssueからKiro CLIが自動的に修正してPRを作成するGitHub Actionsワークフローが含まれています。

## 🚀 機能

- GitHub Issueに `kiro-fix` ラベルを付けると自動的にKiro CLIが起動
- Issueの内容を分析して必要な修正を実施
- 自動的にブランチを作成してコミット
- Pull Requestを自動作成
- 元のIssueにコメントで通知

## 📋 前提条件

1. **Kiro CLIの認証設定**
   - GitHub ActionsでKiro CLIを使用するには、適切な認証設定が必要です
   - AWS IAM Identity Centerまたは他の認証方法を設定してください
   - シークレットとして `KIRO_AUTH_TOKEN` などを設定する必要がある場合があります

2. **リポジトリの権限**
   - GitHub Actionsに以下の権限が必要です：
     - `contents: write` - コードの変更とプッシュ
     - `issues: write` - Issueへのコメント
     - `pull-requests: write` - PRの作成

## 🔧 使い方

### 1. ワークフローファイルの配置

`.github/workflows/kiro-auto-fix.yml` ファイルがリポジトリに配置されていることを確認してください。

### 2. Issueの作成

修正が必要な内容を記載したIssueを作成し、`kiro-fix` ラベルを付けます。

例：
```
タイトル: ログイン機能のバグ修正

本文:
ユーザーがログインしようとすると、エラーが発生します。
src/auth/login.js の validatePassword 関数で
パスワードの検証ロジックが正しく動作していないようです。
```

### 3. 自動実行

ラベルを付けると、GitHub Actionsが自動的に：
1. Kiro CLIをインストール
2. Issueの内容を読み込み
3. 必要な修正を実施
4. 新しいブランチにコミット
5. Pull Requestを作成
6. 元のIssueにコメント

## 📝 ワークフローの詳細

### トリガー条件

- Issueが新規作成され、`kiro-fix` ラベルが付いている
- 既存のIssueに `kiro-fix` ラベルが追加された

### ブランチ命名規則

`kiro-fix/issue-{issue_number}`

例: `kiro-fix/issue-123`

### PR命名規則

`🤖 Fix: {issue_title}`

## ⚙️ カスタマイズ

### ベースブランチの変更

デフォルトは `main` ブランチですが、変更する場合は以下の行を編集してください：

```yaml
base: 'main'  # 'develop' や 'master' など
```

### Kiro CLIのプロンプトカスタマイズ

ワークフロー内の `PROMPT` セクションを編集して、Kiro CLIへの指示をカスタマイズできます：

```yaml
kiro-cli chat --non-interactive << 'PROMPT'
あなたのカスタム指示をここに記載
PROMPT
```

### カスタムエージェントの使用

特定のタスク用にカスタムエージェントを使用する場合：

```yaml
kiro-cli --agent my-custom-agent chat --non-interactive << 'PROMPT'
...
PROMPT
```

## 🔐 セキュリティ考慮事項

1. **認証情報の管理**
   - Kiro CLIの認証トークンはGitHub Secretsに保存してください
   - 環境変数として安全に渡してください

2. **コードレビュー**
   - 自動生成されたPRは必ず人間がレビューしてからマージしてください
   - 自動マージは推奨しません

3. **権限の最小化**
   - 必要最小限の権限のみを付与してください

## 🐛 トラブルシューティング

### Kiro CLIのインストールに失敗する

- ランナーのOSを確認してください（Ubuntu推奨）
- インストールスクリプトのURLが正しいか確認してください

### 認証エラーが発生する

- Kiro CLIの認証設定を確認してください
- 必要なシークレットが設定されているか確認してください

### 変更がコミットされない

- Kiro CLIが実際にファイルを変更したか確認してください
- ワークフローログで詳細を確認してください

## 📚 参考リンク

- [Kiro CLI公式ドキュメント](https://kiro.dev/docs/cli/)
- [Kiro CLIインストール](https://kiro.dev/docs/cli/installation)
- [カスタムエージェント作成](https://kiro.dev/docs/cli/custom-agents/creating)
- [フック機能](https://kiro.dev/docs/cli/hooks)

## 📄 ライセンス

このワークフローはMITライセンスの下で提供されています。
