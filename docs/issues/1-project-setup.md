# Issue #1: プロジェクト基盤構築

## 背景 / 目的
MVP開発を開始するための基盤を構築する。アーキテクチャ設計書に基づいたディレクトリ構造と基本設定を整備し、開発環境を整える。

- 依存: -
- ラベル: setup, infrastructure

## スコープ / 作業項目

- プロジェクトディレクトリ構造の作成（アーキテクチャ設計書 `02_architecture.md` 4.1節参照）
- Tailwind CSS（CDN）の導入と動作確認
- 基本HTMLファイルの作成（index.html, upload.html, style.html, editor.html, complete.html, mypage.html）
- 簡易ルーティングモジュール（router.js）の作成
- .gitignoreの設定

## ゴール / 完了条件（Acceptance Criteria）

- [ ] プロジェクトディレクトリ構造がアーキテクチャ設計書に準拠している
- [ ] Tailwind CSS（CDN）が読み込まれ、動作確認できる
- [ ] 基本的なHTMLファイル（index.html, upload.html, style.html, editor.html, complete.html, mypage.html）が作成されている
- [ ] 簡易ルーティング用のrouter.jsモジュールが作成されている（SPA化準備）
- [ ] .gitignoreが適切に設定されている

## テスト観点

- **ユニットテスト**: router.jsのルーティング機能のテスト
- **手動テスト**: 各HTMLファイルが正しく表示されることを確認
- **検証方法**: ブラウザで各HTMLファイルを開き、Tailwind CSSが適用されていることを確認

## 要確認事項

- プロジェクトルートディレクトリ名の決定（room-designer または room-designer-ai）
- Tailwind CSSのCDN URL（最新版を使用）
