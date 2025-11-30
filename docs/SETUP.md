# Kiro CLI Auto Fix セットアップガイド

このドキュメントでは、Kiro CLI Auto Fix GitHub Actionsの詳細なセットアップ方法を説明します。

## 📦 必要なもの

1. GitHubリポジトリ
2. Kiro CLIアカウント
3. GitHub Actionsの有効化

## 🔧 セットアップ手順

### 1. ワークフローファイルの選択

2つのワークフローファイルが用意されています：

#### 基本版: `kiro-auto-fix.yml`
- シンプルな実装
- 基本的な自動修正機能
- 初めて使う場合におすすめ

#### 高度版: `kiro-auto-fix-advanced.yml`
- カスタムエージェント対応
- テスト自動実行
- より詳細なPR情報
- 本番環境での使用におすすめ

どちらか一方を使用してください（両方使うこともできますが、ラベル名を変えることを推奨）。

### 2. Kiro CLI認証の設定

#### オプション A: 認証トークンを使用（推奨）

1. Kiro CLIで認証トークンを取得
   ```bash
   kiro-cli auth token
   ```

2. GitHubリポジトリのSecretsに追加
   - リポジトリの Settings > Secrets and variables > Actions
   - "New repository secret" をクリック
   - Name: `KIRO_AUTH_TOKEN`
   - Value: 取得したトークン

#### オプション B: AWS IAM Identity Centerを使用

ワークフローファイルに以下を追加：

```yaml
- name: Setup AWS Credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
    aws-region: us-east-1
```

必要なSecrets:
- `AWS_ROLE_ARN`: IAMロールのARN

### 3. リポジトリ権限の設定

#### GitHub Actionsの権限を確認

Settings > Actions > General > Workflow permissions で以下を選択：
- ✅ Read and write permissions
- ✅ Allow GitHub Actions to create and approve pull requests

### 4. カスタムエージェントの設定（高度版のみ）

`.kiro/agents/` ディレクトリにカスタムエージェントを配置：

```bash
mkdir -p .kiro/agents
```

提供されている `issue-fixer.json` を使用するか、独自のエージェントを作成：

```bash
kiro-cli agent create --name my-issue-fixer
```

### 5. ラベルの作成

リポジトリに以下のラベルを作成：

1. **kiro-fix** (必須)
   - Color: `#0E8A16`
   - Description: "Kiro CLIによる自動修正を実行"

2. **automated** (自動追加)
   - Color: `#FBCA04`
   - Description: "自動生成されたPR"

3. **needs-review** (自動追加)
   - Color: `#D93F0B`
   - Description: "レビューが必要"

オプションのラベル（高度版でエージェント選択に使用）:
- **backend**: バックエンド関連の問題
- **frontend**: フロントエンド関連の問題

## 🚀 使用方法

### 基本的な使い方

1. **Issueを作成**
   ```
   タイトル: ログイン時のエラーを修正
   
   本文:
   ユーザーがログインしようとすると500エラーが発生します。
   
   再現手順:
   1. ログインページにアクセス
   2. 正しい認証情報を入力
   3. ログインボタンをクリック
   
   期待される動作:
   ダッシュボードにリダイレクトされる
   
   実際の動作:
   500エラーが表示される
   
   関連ファイル:
   - src/auth/login.js
   - src/middleware/auth.js
   ```

2. **ラベルを追加**
   - `kiro-fix` ラベルを追加

3. **自動実行を待つ**
   - GitHub Actionsが自動的に実行されます
   - 数分後にPRが作成されます

### 高度な使い方

#### カスタムエージェントの指定

Issueの本文に以下を追加：

```markdown
<!-- kiro-agent: issue-fixer -->
```

#### 特定のファイルのみを対象にする

```markdown
対象ファイル:
- src/components/Login.tsx
- src/utils/auth.ts
```

#### テストの実行をスキップ

```markdown
<!-- skip-tests: true -->
```

## 🔍 トラブルシューティング

### ワークフローが実行されない

**原因:**
- ラベル名が間違っている
- GitHub Actionsが無効になっている
- ワークフローファイルの構文エラー

**解決方法:**
1. ラベル名が正確に `kiro-fix` であることを確認
2. Settings > Actions で GitHub Actions が有効か確認
3. ワークフローファイルの YAML 構文を確認

### 認証エラーが発生する

**原因:**
- Kiro CLI の認証トークンが無効
- AWS 認証情報が正しくない

**解決方法:**
1. 新しい認証トークンを生成
2. GitHub Secrets を更新
3. ワークフローを再実行

### PRが作成されない

**原因:**
- Kiro CLI が変更を生成しなかった
- Git の設定に問題がある
- 権限が不足している

**解決方法:**
1. ワークフローログを確認
2. Issue の内容をより具体的にする
3. リポジトリの権限設定を確認

### 変更内容が期待と異なる

**原因:**
- Issue の説明が不明確
- カスタムエージェントの設定が不適切

**解決方法:**
1. Issue により詳細な情報を記載
2. 再現手順を明確にする
3. 期待される動作を具体的に記述
4. カスタムエージェントのプロンプトを調整

## 🎯 ベストプラクティス

### Issue の書き方

良い例:
```markdown
## 問題
ユーザー登録時にメールアドレスの検証が機能していない

## 再現手順
1. /register にアクセス
2. 無効なメールアドレス（例: "invalid"）を入力
3. 送信ボタンをクリック

## 期待される動作
エラーメッセージ「有効なメールアドレスを入力してください」が表示される

## 実際の動作
検証なしで登録が完了してしまう

## 関連ファイル
- src/validators/email.js
- src/components/RegisterForm.tsx

## 提案される修正
email.js の validateEmail 関数に正規表現チェックを追加
```

悪い例:
```markdown
登録がバグってる。直して。
```

### カスタムエージェントの活用

プロジェクトに応じてカスタムエージェントを作成：

```json
{
  "name": "backend-fixer",
  "description": "バックエンドAPIの問題を修正",
  "tools": ["read", "write", "bash"],
  "resources": [
    "file://src/api/**/*.js",
    "file://tests/api/**/*.test.js"
  ],
  "prompt": "Node.js/Express APIの専門家として、RESTful APIの問題を修正してください。"
}
```

### セキュリティ

1. **自動マージは避ける**
   - 必ず人間がレビューする
   - セキュリティの問題がないか確認

2. **機密情報の保護**
   - 認証トークンは必ずSecretsに保存
   - ログに機密情報が出力されないよう注意

3. **権限の最小化**
   - 必要最小限の権限のみを付与
   - 定期的に権限を見直す

## 📊 モニタリング

### 成功率の追跡

GitHub Actions の Insights で以下を確認：
- ワークフローの成功率
- 平均実行時間
- 失敗の原因

### メトリクスの例

- 自動修正の成功率: 目標 80%以上
- PR作成までの時間: 目標 5分以内
- マージされたPRの割合: 目標 70%以上

## 🔄 継続的な改善

1. **フィードバックの収集**
   - 開発者からのフィードバックを集める
   - 失敗したケースを分析

2. **エージェントの改善**
   - プロンプトを調整
   - 新しいツールを追加
   - コンテキストを最適化

3. **ワークフローの最適化**
   - 実行時間の短縮
   - エラーハンドリングの改善
   - 通知の最適化

## 📚 参考資料

- [Kiro CLI公式ドキュメント](https://kiro.dev/docs/cli/)
- [GitHub Actions公式ドキュメント](https://docs.github.com/actions)
- [カスタムエージェント作成ガイド](https://kiro.dev/docs/cli/custom-agents/creating)
- [フック機能リファレンス](https://kiro.dev/docs/cli/hooks)

## 💡 よくある質問

### Q: 複数のIssueを同時に処理できますか？

A: はい、各Issueに対して個別のワークフローが実行されます。

### Q: 特定のファイルタイプのみを対象にできますか？

A: カスタムエージェントの `resources` フィールドでパターンを指定できます。

### Q: 自動修正をスキップする方法は？

A: Issue に `kiro-fix` ラベルを付けなければ実行されません。

### Q: PRのレビュアーを自動的に割り当てられますか？

A: GitHub Actions の `reviewers` パラメータを使用して可能です。

## 🤝 サポート

問題が発生した場合：
1. このリポジトリのIssueを作成
2. [Kiro Discord](https://discord.gg/kiro) で質問
3. ワークフローログを添付
