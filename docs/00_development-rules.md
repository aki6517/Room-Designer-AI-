# Room Designer AI 開発ルール・設定

## 1. 概要

本ドキュメントは、Room Designer AI プロジェクトにおける開発時のルールと設定を定義します。  
プロジェクト全体で一貫性のあるコード品質と開発プロセスを維持するため、以下のルールに従ってください。

---

## 2. コミットメッセージ規約

### 2.1 フォーマット

コミットメッセージは以下の形式に従ってください：

```
<type>(<scope>): <subject>

<body>

<footer>
```

### 2.2 Type（必須）

| Type | 説明 | 例 |
|------|------|-----|
| `feat` | 新機能の追加 | `feat(editor): 家具ドラッグ&ドロップ機能を追加` |
| `fix` | バグ修正 | `fix(upload): 画像アップロード時のエラーハンドリングを修正` |
| `docs` | ドキュメントの変更 | `docs(readme): セットアップ手順を追加` |
| `style` | コードフォーマット（動作に影響しない変更） | `style(editor): インデントを修正` |
| `refactor` | リファクタリング | `refactor(canvas): 家具配置ロジックを共通化` |
| `perf` | パフォーマンス改善 | `perf(image): 画像読み込み処理を最適化` |
| `test` | テストの追加・修正 | `test(utils): 画像変換関数のテストを追加` |
| `chore` | ビルドプロセスやツールの変更 | `chore(deps): 依存関係を更新` |
| `ci` | CI/CD設定の変更 | `ci(github): GitHub Actionsワークフローを追加` |

### 2.3 Scope（任意）

変更が影響する範囲を指定します。例：
- `editor`: エディター機能
- `upload`: アップロード機能
- `style`: スタイル選択機能
- `canvas`: キャンバス関連
- `api`: API関連
- `db`: データベース関連
- `ui`: UIコンポーネント
- `utils`: ユーティリティ関数

### 2.4 Subject（必須）

- 50文字以内で簡潔に記述
- 現在形で記述（例：「追加する」ではなく「追加」）
- 文末にピリオドを付けない
- 日本語で記述

### 2.5 Body（任意）

- 変更の理由や背景を説明
- 72文字で改行
- 現在形で記述

### 2.6 Footer（任意）

- 関連するIssue番号を記載（例：`Closes #123`）
- 破壊的変更がある場合は `BREAKING CHANGE:` を記載

### 2.7 コミットメッセージ例

```
feat(editor): 家具の回転機能を追加

家具を選択した状態でRキーを押すと90度回転する機能を実装。
キーボードショートカットのヘルプにも追加。

Closes #45
```

```
fix(upload): HEIC形式の画像変換エラーを修正

heic2anyライブラリのエラーハンドリングを改善し、
変換失敗時に適切なエラーメッセージを表示するように修正。
```

---

## 3. 言語・コミュニケーション

### 3.1 基本方針

- **回答は基本的に日本語で行うこと**
- コード内のコメントも日本語で記述
- 変数名・関数名は英語（camelCase）を使用
- コミットメッセージは日本語で記述

### 3.2 例外

- APIエンドポイント、環境変数名は英語
- 技術的な専門用語は英語のまま使用可能（例：`useState`, `useEffect`）
- 外部ライブラリのドキュメント参照時は英語でも可

---

## 4. コードスタイルルール

### 4.1 基本原則

- **Lintに準拠**: ESLintの設定に従い、エラーや警告を解消すること
- **Prettierでフォーマット**: コードは自動フォーマットツール（Prettier）で整形すること
- **TypeScriptの型を活用**: 可能な限り型を明示し、`any`の使用を避ける
- **冗長なコードの回避**: 重複コードを避け、共通化を検討する

### 4.2 フォーマット設定

#### Prettier設定（`.prettierrc`）

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

#### ESLint設定

- TypeScript ESLint推奨設定を使用
- React Hooksのルールを有効化
- 未使用変数はエラー（`_`で始まる変数は除外）

### 4.3 命名規則

#### 変数・関数

- **camelCase**を使用
- 関数名は動詞で始める（例：`getProject`, `saveImage`）
- 真偽値を返す関数は`is`, `has`, `can`で始める（例：`isValid`, `hasPermission`）

```typescript
// ✅ 良い例
const projectName = 'リビング';
const getUserProjects = () => {};
const isValidImage = (file: File) => {};

// ❌ 悪い例
const ProjectName = 'リビング';
const get_user_projects = () => {};
const checkImage = (file: File) => {}; // 真偽値を返すならisValidImage
```

#### コンポーネント

- **PascalCase**を使用
- ファイル名とコンポーネント名を一致させる

```typescript
// ✅ 良い例
// components/ProjectCard.tsx
export const ProjectCard = () => {};

// ❌ 悪い例
export const projectCard = () => {};
```

#### 定数

- **UPPER_SNAKE_CASE**を使用（環境変数、設定値など）

```typescript
// ✅ 良い例
const MAX_FILE_SIZE = 10 * 1024 * 1024; // 10MB
const API_BASE_URL = 'https://api.example.com';

// ❌ 悪い例
const maxFileSize = 10 * 1024 * 1024;
```

### 4.4 コメントの書き方

#### 関数・クラスのコメント

```typescript
/**
 * プロジェクトを保存する
 * @param project - 保存するプロジェクトデータ
 * @param projectId - プロジェクトID（新規作成時はundefined）
 * @returns 保存されたプロジェクトID
 * @throws {Error} 保存に失敗した場合
 */
const saveProject = async (
  project: Project,
  projectId?: string
): Promise<string> => {
  // 実装
};
```

#### インラインコメント

- **なぜ**そのコードが必要かを説明する
- **何を**しているかは、コード自体で明確にする
- 日本語で記述

```typescript
// ✅ 良い例
// HEIC形式はブラウザで直接表示できないため、JPEGに変換
const convertedImage = await convertHeicToJpeg(file);

// ❌ 悪い例
// 画像を変換する
const convertedImage = await convertHeicToJpeg(file);
```

### 4.5 ファイル構造

#### ディレクトリ構成

```
src/
├── components/          # Reactコンポーネント（Phase 2）
│   ├── editor/
│   ├── upload/
│   └── ui/
├── lib/                # ユーティリティ関数
│   ├── image.ts
│   ├── canvas.ts
│   └── storage.ts
├── types/              # TypeScript型定義
│   └── index.ts
├── styles/             # スタイルファイル
│   └── globals.css
└── main.tsx            # エントリーポイント
```

#### ファイル命名

- コンポーネント: `PascalCase.tsx`（例：`ProjectCard.tsx`）
- ユーティリティ: `camelCase.ts`（例：`imageUtils.ts`）
- 型定義: `camelCase.ts`（例：`projectTypes.ts`）

### 4.6 インポート順序

1. 外部ライブラリ（React, サードパーティ）
2. 内部モジュール（`@/`, `@shared/`など）
3. 相対パス（`./`, `../`）
4. 型定義のみのインポート（`type`キーワードを使用）

```typescript
// ✅ 良い例
import { useState, useEffect } from 'react';
import { Button } from '@/components/ui/button';
import { Project } from '@/types';
import type { ProjectData } from '@/types';

import { formatDate } from './utils';
import type { EditorConfig } from './types';
```

---

## 5. コード品質ルール

### 5.1 冗長なコードの回避

#### 重複コードの共通化

- 3回以上同じコードが出現する場合は関数化を検討
- 類似した処理は共通関数に抽出

```typescript
// ❌ 悪い例（重複）
const validateImage1 = (file: File) => {
  if (file.size > 10 * 1024 * 1024) {
    throw new Error('ファイルサイズが大きすぎます');
  }
  if (!file.type.startsWith('image/')) {
    throw new Error('画像ファイルを選択してください');
  }
};

const validateImage2 = (file: File) => {
  if (file.size > 10 * 1024 * 1024) {
    throw new Error('ファイルサイズが大きすぎます');
  }
  if (!file.type.startsWith('image/')) {
    throw new Error('画像ファイルを選択してください');
  }
};

// ✅ 良い例（共通化）
const MAX_IMAGE_SIZE = 10 * 1024 * 1024;

const validateImage = (file: File): void => {
  if (file.size > MAX_IMAGE_SIZE) {
    throw new Error('ファイルサイズが大きすぎます');
  }
  if (!file.type.startsWith('image/')) {
    throw new Error('画像ファイルを選択してください');
  }
};
```

#### DRY原則（Don't Repeat Yourself）

- 同じ情報を複数箇所で管理しない
- 定数は1箇所で定義し、再利用する

### 5.2 関数の責務

- 1つの関数は1つの責務のみを持つ
- 関数は短く保つ（50行以内を目安）
- 複雑な処理は小さな関数に分割

```typescript
// ❌ 悪い例（責務が多すぎる）
const processImage = async (file: File) => {
  // バリデーション
  if (file.size > MAX_SIZE) throw new Error('...');
  
  // 変換
  const converted = await convertHeicToJpeg(file);
  
  // リサイズ
  const resized = await resizeImage(converted, 1920, 1080);
  
  // 保存
  await saveToIndexedDB(resized);
  
  // UI更新
  updatePreview(resized);
  
  // アナリティクス送信
  trackEvent('image_uploaded');
};

// ✅ 良い例（責務を分割）
const validateImageFile = (file: File): void => {
  if (file.size > MAX_SIZE) throw new Error('...');
};

const processAndSaveImage = async (file: File): Promise<string> => {
  const converted = await convertHeicToJpeg(file);
  const resized = await resizeImage(converted, 1920, 1080);
  return await saveToIndexedDB(resized);
};

const handleImageUpload = async (file: File): Promise<void> => {
  validateImageFile(file);
  const imageId = await processAndSaveImage(file);
  updatePreview(imageId);
  trackEvent('image_uploaded');
};
```

### 5.3 エラーハンドリング

- エラーは適切にキャッチし、ユーザーに分かりやすいメッセージを表示
- 予期しないエラーはログに記録

```typescript
// ✅ 良い例
try {
  const image = await loadImage(url);
  return image;
} catch (error) {
  console.error('画像の読み込みに失敗しました:', error);
  throw new Error('画像を読み込めませんでした。もう一度お試しください。');
}
```

---

## 6. セキュリティルール

### 6.1 基本原則

- **セキュリティに配慮**: ユーザー入力の検証、XSS対策、CSRF対策を実施
- **機密情報の保護**: APIキー、パスワードなどの機密情報をコードに直接記述しない
- **依存関係の管理**: 定期的に依存関係を更新し、脆弱性をチェック

### 6.2 入力検証

- ユーザー入力は必ず検証する
- ファイルアップロード時はファイルタイプとサイズをチェック
- SQLインジェクション対策（Phase 2以降、Supabase使用時は自動的に保護される）

```typescript
// ✅ 良い例
const validateFileUpload = (file: File): void => {
  const allowedTypes = ['image/jpeg', 'image/png', 'image/heic'];
  const maxSize = 10 * 1024 * 1024; // 10MB

  if (!allowedTypes.includes(file.type)) {
    throw new Error('許可されていないファイル形式です');
  }
  if (file.size > maxSize) {
    throw new Error('ファイルサイズが大きすぎます');
  }
};
```

### 6.3 XSS対策

- ユーザー入力のHTMLエスケープ
- `innerHTML`の使用を避け、`textContent`を使用
- Reactを使用する場合は自動的にエスケープされる

```typescript
// ❌ 悪い例
element.innerHTML = userInput; // XSS脆弱性

// ✅ 良い例
element.textContent = userInput; // 安全
// または React の場合
<div>{userInput}</div> // 自動的にエスケープされる
```

### 6.4 環境変数

- 機密情報は環境変数で管理
- `.env`ファイルは`.gitignore`に追加
- 環境変数の例は`.env.example`に記載

```typescript
// ✅ 良い例
const API_KEY = import.meta.env.VITE_OPENAI_API_KEY;

if (!API_KEY) {
  throw new Error('APIキーが設定されていません');
}
```

### 6.5 依存関係のセキュリティ

- 定期的に`npm audit`を実行
- 脆弱性が見つかった場合は速やかに修正

```bash
npm audit
npm audit fix
```

---

## 7. 標準設定の採用

### 7.1 デフォルトの標準設定を採用

- フレームワークやライブラリの推奨設定を優先
- カスタマイズは必要最小限に留める
- 設定ファイルは明示的に理由をコメントで記載

### 7.2 技術スタックのバージョン

- 要件定義書・アーキテクチャ設計書に記載されたバージョンを遵守
- バージョンアップが必要な場合は、理由を明確にして承認を得る

#### MVP Phase（Phase 1）

- Vanilla JavaScript（ES2022+）
- Tailwind CSS（CDN利用）
- HTML5 Canvas + Fabric.js

#### Phase 2以降

- React 18
- TypeScript 5.x
- Zustand（状態管理）
- Vite（ビルドツール）

### 7.3 設定ファイルの管理

- 設定ファイルはプロジェクトルートに配置
- 設定の変更理由はコメントで明記

```typescript
// vite.config.ts
export default defineConfig({
  // React Fast Refreshを有効化（開発体験向上のため）
  plugins: [react()],
  
  // パスエイリアス設定（@/でsrc/を参照可能にする）
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

---

## 8. 統一感の維持

### 8.1 コードスタイルの統一

- PrettierとESLintの設定を全員で共有
- コミット前に自動フォーマットを実行

```bash
# フォーマットチェック
npm run format:check

# フォーマット実行
npm run format

# Lintチェック
npm run lint

# Lint自動修正
npm run lint:fix
```

### 8.2 コンポーネント設計の統一

- コンポーネントの構造を統一（Props型定義、エクスポート方法など）
- UIコンポーネントは再利用可能な形で設計

```typescript
// ✅ 統一されたコンポーネント構造
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

export const Button = ({ label, onClick, variant = 'primary', disabled = false }: ButtonProps) => {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`btn btn-${variant}`}
    >
      {label}
    </button>
  );
};
```

### 8.3 命名の統一

- プロジェクト全体で命名規則を統一
- 既存のコードスタイルに合わせる

---

## 9. ドキュメント作成ルール

### 9.1 Markdown形式

- ドキュメントはMarkdown形式で記述
- 見出し構造を適切に使用（`#`, `##`, `###`）
- コードブロックには言語指定を付ける

```markdown
## セクション名

説明文...

```typescript
// コード例
const example = () => {};
```
```

### 9.2 ドキュメントの配置

- 設計書は`docs/`ディレクトリに配置
- ファイル名は`00_`, `01_`などの番号で順序を明確化

```
docs/
├── 00_development-rules.md  # 開発ルール（本ファイル）
├── 01_requirements.md       # 要件定義
├── 02_architecture.md       # アーキテクチャ設計
├── 03_database.md           # データベース設計
├── 04_api.md                # API設計
└── 05_sitemap.md            # サイトマップ設計
```

### 9.3 コメントとドキュメント

- 公開APIはJSDocでドキュメント化
- 複雑なロジックはコメントで説明

---

## 10. 開発フロー

### 10.1 ブランチ戦略

- `main`: 本番環境用ブランチ（保護）
- `develop`: 開発用ブランチ
- `feature/*`: 機能追加用ブランチ
- `fix/*`: バグ修正用ブランチ

### 10.2 プルリクエスト

- プルリクエスト作成前に以下を確認：
  - [ ] Lintエラーがない
  - [ ] 型エラーがない
  - [ ] テストが通る（Phase 2以降）
  - [ ] ドキュメントを更新（必要に応じて）

### 10.3 コードレビュー

- コードレビュー時は以下を確認：
  - コードスタイルの統一
  - セキュリティ上の問題
  - パフォーマンスの問題
  - テストカバレッジ（Phase 2以降）

---

## 11. 禁止事項

### 11.1 明示的に指示されていない変更

- **明示的に指示されていない変更は行わない**
- 必要と思われる変更がある場合は、まず提案として報告し、承認を得てから実施

### 11.2 UI/UXデザインの変更

- **UI/UXデザインの変更（レイアウト、色、フォント、間隔など）は禁止**
- 変更が必要な場合は、必ず事前に理由を示し、承認を得てから行う

### 11.3 技術スタックの変更

- **技術スタックに記載のバージョン（APIやフレームワーク、ライブラリ等）を勝手に変更しない**
- 変更が必要な場合は、その理由を明確にして承認を得るまでは変更を行わない

---

## 12. 参考資料

- [要件定義書](./01_requirements.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [データベース設計書](./03_database.md)
- [API設計書](./04_api.md)
- [サイトマップ設計書](./05_sitemap.md)

---

## 13. 変更履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2025-01-15 | 初版作成 |

---

**ドキュメント終了**
