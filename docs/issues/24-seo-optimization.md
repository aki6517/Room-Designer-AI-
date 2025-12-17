# Issue #24: SEO最適化とメタタグ設定

## 背景 / 目的
検索エンジン最適化のためのメタタグと構造化データを設定する。検索エンジンでの可視性を向上させる。

- 依存: #23
- ラベル: frontend, seo

## スコープ / 作業項目

- 各ページへの適切なtitleタグ設定
- 各ページへの適切なmeta description設定
- OGP（Open Graph Protocol）タグの設定
- Twitter Cardタグの設定
- 構造化データ（JSON-LD）の設定
- サイトマップ（sitemap.xml）の生成
- robots.txtの設定

## ゴール / 完了条件（Acceptance Criteria）

- [ ] 各ページに適切なtitleタグが設定されている
- [ ] 各ページに適切なmeta descriptionが設定されている
- [ ] OGP（Open Graph Protocol）タグが設定されている
- [ ] Twitter Cardタグが設定されている
- [ ] 構造化データ（JSON-LD）が設定されている
- [ ] サイトマップ（sitemap.xml）が生成されている
- [ ] robots.txtが設定されている

## テスト観点

- **SEOテスト**: LighthouseでのSEOスコア確認
- **OGPテスト**: SNSでのシェア時のプレビュー確認
- **検証方法**: Google Search Consoleでの構造化データの確認、OGPデバッガーでの確認

## 要確認事項

- 各ページのtitleとdescriptionの最終確定
- OGP画像の準備（1200x630px推奨）
