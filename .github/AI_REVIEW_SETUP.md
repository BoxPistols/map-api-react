# AI レビュー設定ガイド

このリポジトリでは **GitHub Copilot** でAIコードレビューを行います。

---

## 1. GitHub Copilot Code Review 設定

### 必要条件
- GitHub Copilot Enterprise または Copilot for Business ライセンス

### 設定手順

1. **リポジトリ設定を開く**
   - リポジトリ → Settings → Code review → Copilot

2. **Copilot Code Review を有効化**
   - "Enable Copilot code review" をオンにする

3. **自動レビューの設定（オプション）**
   - "Automatically request review" を有効にすると、PR作成時に自動レビュー

### 使い方

| 方法 | 説明 |
|------|------|
| 自動 | PR作成時に自動でレビューリクエスト |
| 手動 | PRの "Reviewers" から Copilot を選択 |
| コメント | PR内で `@github-copilot` をメンション |

---

## 2. トラブルシューティング

### Copilot レビューが表示されない

1. Copilot ライセンスが有効か確認
2. リポジトリ設定で Copilot Code Review が有効か確認
3. Organization 設定で Copilot が許可されているか確認
