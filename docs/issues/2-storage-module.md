# Issue #2: Storage Module実装（LocalStorage + IndexedDB）

## 背景 / 目的
プロジェクトデータと画像データを永続化するためのストレージモジュールを実装する。MVPではサーバーサイド不要のため、クライアントサイドのLocalStorageとIndexedDBを使用する。

- 依存: #1
- ラベル: backend, storage

## スコープ / 作業項目

- IndexedDBデータベース「RoomDesignerDB」の作成とスキーマ定義（データベース設計書 `03_database.md` 2.3節参照）
- プロジェクトデータのCRUD操作（保存・取得・更新・削除）
- 画像データ（Base64）の保存・取得・削除機能
- LocalStorageへのプロジェクトメタデータ一覧の保存
- エラーハンドリング（容量超過、DB未対応ブラウザなど）

## ゴール / 完了条件（Acceptance Criteria）

- [ ] IndexedDBのデータベース「RoomDesignerDB」が作成できる
- [ ] プロジェクトデータの保存・取得・更新・削除ができる
- [ ] 画像データ（Base64）の保存・取得・削除ができる
- [ ] LocalStorageにプロジェクトメタデータ一覧が保存できる
- [ ] エラーハンドリングが実装されている（容量超過、DB未対応ブラウザなど）

## テスト観点

- **ユニットテスト**: 各CRUD操作のテスト
- **統合テスト**: IndexedDBとLocalStorageの連携テスト
- **エラーテスト**: 容量超過時のエラーハンドリングテスト
- **検証方法**: ブラウザの開発者ツールでIndexedDBとLocalStorageの内容を確認

## 要確認事項

- IndexedDBのブラウザ対応状況（Safari、Firefoxでの動作確認）
- LocalStorageの5MB上限を超えた場合の処理方法
