# サンプルIssue例

このファイルには、Kiro CLI Auto Fixで使用できるIssueの例が含まれています。

## 例1: バグ修正

```markdown
タイトル: ログイン時のパスワード検証エラー

## 問題の説明
ユーザーがログインしようとすると、正しいパスワードを入力しても
「パスワードが間違っています」というエラーが表示されます。

## 再現手順
1. ログインページ（/login）にアクセス
2. 有効なメールアドレスを入力: user@example.com
3. 正しいパスワードを入力
4. 「ログイン」ボタンをクリック

## 期待される動作
ダッシュボード（/dashboard）にリダイレクトされる

## 実際の動作
「パスワードが間違っています」というエラーメッセージが表示される

## 関連ファイル
- src/auth/login.js
- src/utils/password.js

## エラーメッセージ
```
Error: Password validation failed
  at validatePassword (src/utils/password.js:15)
  at login (src/auth/login.js:42)
```

## 提案される修正方法
password.js の validatePassword 関数で、
bcrypt.compare の結果を正しく評価していない可能性があります。
```

ラベル: `kiro-fix`, `bug`, `backend`

---

## 例2: 機能追加

```markdown
タイトル: ユーザープロフィールにアバター画像を追加

## 機能の説明
ユーザーがプロフィールページでアバター画像をアップロードできるようにする

## 要件
1. プロフィールページに画像アップロードボタンを追加
2. 画像のプレビュー機能
3. 対応フォーマット: JPG, PNG, GIF
4. 最大ファイルサイズ: 5MB
5. 画像は自動的に200x200pxにリサイズ

## 関連ファイル
- src/components/Profile.tsx
- src/api/user.js
- src/utils/imageUpload.js

## 実装の提案
1. React の useState でアップロード状態を管理
2. FileReader API で画像プレビュー
3. FormData で画像をサーバーに送信
4. サーバー側で sharp ライブラリを使用してリサイズ

## 参考
類似の実装が src/components/PostImage.tsx にあります
```

ラベル: `kiro-fix`, `enhancement`, `frontend`

---

## 例3: パフォーマンス改善

```markdown
タイトル: ダッシュボードの読み込み速度を改善

## 問題の説明
ダッシュボードページの初期読み込みに10秒以上かかっています。

## 現在の動作
- すべてのデータを一度に取得している
- 不要なデータも含まれている
- レンダリングがブロックされている

## 期待される動作
- 初期読み込みは2秒以内
- 必要なデータのみを取得
- 段階的にコンテンツを表示

## 関連ファイル
- src/pages/Dashboard.tsx
- src/api/dashboard.js
- src/hooks/useDashboardData.js

## 提案される改善策
1. データ取得をページネーション化
2. React.lazy() でコンポーネントを遅延読み込み
3. useMemo でデータをメモ化
4. 不要なAPIコールを削除

## パフォーマンス測定結果
```
Initial Load: 10.5s
Time to Interactive: 12.3s
First Contentful Paint: 3.2s
```

## 目標
```
Initial Load: < 2s
Time to Interactive: < 3s
First Contentful Paint: < 1s
```
```

ラベル: `kiro-fix`, `performance`, `frontend`

---

## 例4: セキュリティ修正

```markdown
タイトル: XSS脆弱性の修正

## セキュリティ問題の説明
ユーザー入力がサニタイズされずに表示されており、
XSS攻撃の可能性があります。

## 影響範囲
- コメント機能
- ユーザープロフィールの自己紹介欄
- 投稿のタイトルと本文

## 再現手順
1. コメント欄に以下を入力:
   ```html
   <script>alert('XSS')</script>
   ```
2. コメントを投稿
3. ページをリロード
4. アラートが表示される

## 期待される動作
HTMLタグがエスケープされ、テキストとして表示される

## 関連ファイル
- src/components/Comment.tsx
- src/components/UserProfile.tsx
- src/components/Post.tsx
- src/utils/sanitize.js

## 提案される修正方法
1. DOMPurify ライブラリを使用してHTMLをサニタイズ
2. React の dangerouslySetInnerHTML を使用している箇所を修正
3. サーバー側でも入力検証を追加

## 参考
OWASP XSS Prevention Cheat Sheet:
https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
```

ラベル: `kiro-fix`, `security`, `critical`

---

## 例5: テストの追加

```markdown
タイトル: ユーザー認証機能のユニットテストを追加

## 説明
auth.js モジュールにユニットテストが不足しています。

## 必要なテストケース

### login 関数
- ✅ 正しい認証情報でログイン成功
- ✅ 間違ったパスワードでログイン失敗
- ✅ 存在しないユーザーでログイン失敗
- ✅ 空の入力でエラー
- ✅ 無効なメールフォーマットでエラー

### register 関数
- ✅ 新規ユーザー登録成功
- ✅ 既存のメールアドレスで登録失敗
- ✅ 弱いパスワードで登録失敗
- ✅ 必須フィールドが空で登録失敗

### logout 関数
- ✅ ログアウト成功
- ✅ セッションが削除される
- ✅ トークンが無効化される

## 関連ファイル
- src/auth/auth.js (テスト対象)
- tests/auth/auth.test.js (作成が必要)

## テストフレームワーク
- Jest
- Supertest (API テスト用)

## カバレッジ目標
- 行カバレッジ: 90%以上
- 分岐カバレッジ: 85%以上

## 参考
既存のテスト: tests/user/user.test.js
```

ラベル: `kiro-fix`, `testing`, `backend`

---

## 例6: ドキュメント改善

```markdown
タイトル: API ドキュメントの更新

## 問題
API ドキュメントが古く、最新のエンドポイントが記載されていません。

## 不足している情報
1. 新しい `/api/v2/users` エンドポイント
2. 認証方法の変更（JWT → OAuth2）
3. レスポンスフォーマットの変更
4. エラーコードの一覧

## 更新が必要なファイル
- docs/api/README.md
- docs/api/authentication.md
- docs/api/endpoints/users.md

## 含めるべき情報

### エンドポイント情報
- HTTPメソッド
- URL
- リクエストパラメータ
- リクエストボディの例
- レスポンスの例
- エラーレスポンスの例
- 認証要件

### 例
```markdown
## GET /api/v2/users/:id

ユーザー情報を取得します。

### 認証
OAuth2 Bearer Token が必要です。

### パラメータ
- `id` (required): ユーザーID

### レスポンス例
\`\`\`json
{
  "id": "123",
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2025-01-01T00:00:00Z"
}
\`\`\`
```

## 参考
- 実装: src/api/v2/users.js
- OpenAPI仕様: openapi.yaml
```

ラベル: `kiro-fix`, `documentation`

---

## 使用方法

これらの例を参考に、実際のIssueを作成してください：

1. 上記の例をコピー
2. プロジェクトに合わせて内容を調整
3. `kiro-fix` ラベルを追加
4. Issueを作成

Kiro CLIが自動的に修正を試み、Pull Requestを作成します。
