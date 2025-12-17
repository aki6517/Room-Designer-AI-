# Room Designer AI 要件定義書（補足版）

## 1. プロジェクト概要

### 1.1 アプリケーション名
**Room Designer AI** （部屋デザインAI）

### 1.2 目的
- **解決したい課題**: 引っ越しや模様替えの際に、実際に家具を動かす前に理想的なレイアウトをシミュレーションしたいが、既存のツールは専門的で使いにくい
- **提供価値**: 「どうぶつの森」のような直感的操作で、誰でも簡単に部屋のレイアウトをデザインでき、AIが最適な配置を提案してくれる

### 1.3 ターゲットユーザー
- **メインターゲット**: 20-40代の引っ越し・模様替えを検討している人
- **サブターゲット**: インテリアコーディネーター、不動産業者、家具販売店
- **想定ユーザー数**: 初期〜1,000人、1年後〜10,000人

### 1.4 開発規模・体制
- **開発体制**: 個人開発（非エンジニア、AI開発ツールCursor使用）
- **開発期間**: MVP 2-3ヶ月、フル機能 6ヶ月
- **技術スタック**: HTML/CSS/JavaScript（React化は検討）、AI API（Replicate/Stability AI）

### 1.5 プロジェクト成果物（補足）
- Webアプリケーション（PWA対応検討）
- ユーザーガイド・ヘルプドキュメント
- 技術ドキュメント（API仕様、DB設計）

---

## 2. 機能要件

### 2.1 MVP機能（最小限の実装）

#### 機能1: 部屋写真アップロード機能
- **概要**: ユーザーが自分の部屋の写真をアップロード
- **詳細仕様**:
  - 画像形式: JPG, PNG, HEIC（最大10MB）
  - アップロード方法: ドラッグ&ドロップ、ファイル選択、カメラ撮影（モバイル）
  - プレビュー表示機能
  - 画像の基本的なトリミング・回転機能
- **技術要件**:
  - FileReader API
  - Canvas APIによる画像処理
  - HEIC→JPEG変換ライブラリ（heic2any）【補足】
- **成功基準**: 5秒以内にアップロード完了、プレビュー表示
- **エラーハンドリング（補足）**:
  - ファイルサイズ超過時のエラーメッセージ
  - 非対応形式の警告表示
  - アップロード失敗時のリトライ機能

#### 機能2: インテリアスタイル選択機能
- **概要**: デザインしたい部屋のスタイルを選択
- **詳細仕様**:
  - スタイル選択肢:
    1. 北欧（Scandinavian）
    2. モダン（Modern）
    3. インダストリアル（Industrial）
    4. 和モダン（Japanese Modern）
    5. ボヘミアン（Bohemian）
    6. ラグジュアリー（Luxury）
  - 各スタイルの説明文・参考画像表示
  - スタイルミックスオプション（2つまで選択可能）
- **UI/UX**:
  - カード形式で視覚的に選択
  - ホバーで詳細情報表示
  - 選択時のアニメーション
- **成功基準**: 3クリック以内でスタイル確定
- **データ構造（補足）**:
  ```javascript
  {
    id: "scandinavian",
    name: "北欧",
    nameEn: "Scandinavian",
    description: "シンプルで機能的、自然素材を活かした温かみのあるスタイル",
    colors: ["#FFFFFF", "#F5F5DC", "#8B7355"],
    thumbnailUrl: "/styles/scandinavian.jpg",
    keywords: ["シンプル", "ナチュラル", "木目", "白基調"]
  }
  ```

#### 機能3: 家具配置キャンバス（どうぶつの森風）
- **概要**: ドラッグ&ドロップで家具を自由に配置
- **詳細仕様**:
  - **家具ライブラリ**:
    - 基本家具（最低20種類）:
      - リビング: ソファ、テーブル、テレビ台、ラグ
      - ダイニング: ダイニングテーブル、椅子
      - 寝室: ベッド、サイドテーブル、クローゼット
      - 共通: 観葉植物、照明、カーテン、本棚、デスク
    - 各家具に3-5種類のバリエーション（色・サイズ）
  - **配置機能**:
    - 左側パレットから家具をドラッグ
    - キャンバス上でドロップして配置
    - 配置後も移動・回転・削除可能
    - グリッドスナップ機能（40px単位）
    - 複数選択・一括移動
  - **表示オプション**:
    - トップビュー（俯瞰図）: メイン表示
    - グリッド表示/非表示切替
    - ルーラー（定規）表示
- **技術要件**:
  - HTML5 Canvas または SVG
  - Drag and Drop API
  - Transform（移動・回転）
- **成功基準**: 10個の家具を1分以内に配置可能
- **キーボードショートカット（補足）**:
  - Delete/Backspace: 選択中の家具を削除
  - Ctrl+Z: 元に戻す
  - Ctrl+Shift+Z: やり直し
  - R: 選択中の家具を90度回転
  - G: グリッド表示切替

#### 機能4: AI自動配置提案機能（簡易版）
- **概要**: 選択したスタイルに基づいてAIが家具配置を提案
- **詳細仕様**:
  - ユーザーが選択した家具を使用
  - スタイルの特徴を反映した配置
  - 提案パターンを3つ生成
  - 提案を採用するか、手動調整可能
- **AI処理**:
  - ルールベースアルゴリズム（MVP段階）:
    - 家具間の適切な距離（動線確保）
    - スタイル別の配置パターン（中心配置 vs 壁寄せ など）
    - 視覚的バランス（シンメトリー vs アシンメトリー）
  - 将来的にML/LLMベース（GPT-4 Vision等）に移行
- **成功基準**: 3秒以内に提案生成、70%以上のユーザーが提案を参考にする
- **ルールベースロジック詳細（補足）**:
  ```javascript
  // 動線確保ルール
  const MINIMUM_PATH_WIDTH = 80; // cm
  // スタイル別配置パターン
  const STYLE_PATTERNS = {
    scandinavian: { centerFocus: true, symmetry: "soft" },
    industrial: { wallAlign: true, symmetry: "none" },
    // ...
  };
  ```

#### 機能5: レイアウト保存・共有機能
- **概要**: 作成したレイアウトを保存・共有
- **詳細仕様**:
  - **保存機能**:
    - ブラウザローカルストレージに保存
    - プロジェクト名付け
    - 保存日時自動記録
    - 最大10プロジェクト保存可能
  - **エクスポート機能**:
    - PNG画像としてダウンロード（高解像度）
    - PDFレポート生成（家具リスト付き）
  - **共有機能**:
    - 共有用URL生成（Read-only）
    - SNSシェアボタン（Twitter, Instagram, Pinterest）
- **技術要件**:
  - LocalStorage API
  - Canvas to Image変換
  - URL短縮サービス連携
- **成功基準**: ワンクリックで保存・共有可能
- **データ容量管理（補足）**:
  - LocalStorage上限（5MB）を考慮した圧縮処理
  - 古いプロジェクトの自動アーカイブ提案
  - IndexedDBへの移行オプション（Phase 2）

#### 機能6: レスポンシブデザイン
- **概要**: PC・タブレット・スマホで快適に利用可能
- **詳細仕様**:
  - **デスクトップ（1024px以上）**:
    - 左パレット、中央キャンバス、右プロパティの3カラムレイアウト
  - **タブレット（768-1023px）**:
    - 2カラムレイアウト（パレット折りたたみ可能）
  - **スマホ（〜767px）**:
    - 1カラム、下部に家具パレット
    - タッチ操作最適化（ピンチズーム、2本指回転）
- **成功基準**: 全デバイスで操作可能、モバイル離脱率50%以下
- **ブレークポイント詳細（補足）**:
  ```css
  /* Small Mobile */
  @media (max-width: 479px) { }
  /* Large Mobile */
  @media (min-width: 480px) and (max-width: 767px) { }
  /* Tablet */
  @media (min-width: 768px) and (max-width: 1023px) { }
  /* Desktop */
  @media (min-width: 1024px) and (max-width: 1439px) { }
  /* Large Desktop */
  @media (min-width: 1440px) { }
  ```

---

### 2.2 将来実装機能（Phase 2以降）

#### 機能7: AI画像生成による部屋認識・3D化
- **実装優先度**: 高（Phase 2）
- **技術要件**: Replicate API（ControlNet）、Three.js / React Three Fiber、WebGL

#### 機能8: 実家具画像アップロード・切り抜き機能
- **実装優先度**: 高（Phase 2）
- **技術要件**: Background Removal API、Canvas Image Manipulation

#### 機能9: AR機能（拡張現実での家具配置）
- **実装優先度**: 中（Phase 3）
- **技術要件**: WebXR Device API、AR.js / 8th Wall

#### 機能10: コミュニティ機能
- **実装優先度**: 中（Phase 3）
- **技術要件**: バックエンド構築（Firebase / Supabase）、ユーザー認証

#### 機能11: 家具購入連携機能
- **実装優先度**: 高（Phase 2）
- **マネタイズ**: アフィリエイト収益

#### 機能12: AIチャットアシスタント
- **実装優先度**: 中（Phase 3）
- **技術要件**: GPT-4 API / Claude API

#### 機能13: 複数部屋対応・間取り図作成
- **実装優先度**: 低（Phase 4）

#### 機能14: プロフェッショナルモード
- **実装優先度**: 低（Phase 4）
- **有料プラン（月額¥2,980）**

---

## 3. 非機能要件

### 3.1 パフォーマンス
| 指標 | 目標値 | 計測方法 |
|------|--------|----------|
| ページ読み込み（FCP） | 3秒以内 | Lighthouse |
| 画像アップロード | 5秒以内（10MB） | Performance API |
| AI提案生成 | 10秒以内 | Console計測 |
| 操作レスポンス | 60fps維持 | Chrome DevTools |
| メモリ使用量（補足） | 200MB以下 | Chrome Task Manager |

### 3.2 セキュリティ
- **データ保護**: ユーザー画像はローカルストレージのみ（サーバー保存時は暗号化）
- **API保護**: APIキーの環境変数管理、レート制限
- **XSS対策**: 入力値のサニタイズ
- **CSP設定（補足）**: Content-Security-Policy ヘッダーの適切な設定
- **CORS設定（補足）**: API呼び出し時の適切なオリジン制御

### 3.3 ユーザビリティ
- **学習コスト**: 初回利用で5分以内に基本操作習得
- **アクセシビリティ**: WCAG 2.1 AA準拠、キーボード操作対応
- **多言語対応**: 日本語・英語（Phase 2）
- **オンボーディング（補足）**:
  - 初回利用時のチュートリアルツアー
  - ツールチップによるヘルプ
  - サンプルプロジェクトの提供

### 3.4 互換性
- **ブラウザ**: Chrome 90+, Safari 14+, Firefox 88+, Edge 90+
- **デバイス**: iOS 14+, Android 10+
- **画面解像度**: 320px〜4K対応
- **非対応ブラウザの対応（補足）**: 
  - グレースフルデグラデーション
  - 推奨ブラウザへの誘導メッセージ

### 3.5 保守性
- **コード**: TypeScript化（Phase 2）、コンポーネント化
- **ドキュメント**: README, API仕様書、ユーザーガイド
- **テスト**: ユニットテスト、E2Eテスト（Playwright）
- **コーディング規約（補足）**:
  - ESLint + Prettier による自動フォーマット
  - コンポーネント命名規則（PascalCase）
  - 関数命名規則（camelCase、動詞始まり）

### 3.6 可用性（補足）
- **目標稼働率**: 99.5%（月間ダウンタイム約3.6時間以内）
- **エラー監視**: Sentry等によるエラートラッキング
- **バックアップ**: LocalStorageデータのエクスポート機能

---

## 4. 技術スタック

### 4.1 フロントエンド
| Phase | 技術 | 理由 |
|-------|------|------|
| MVP | Vanilla JS + HTML5 Canvas | 学習コスト低、高速な初期開発 |
| Phase 2 | React 18+ + TypeScript | 保守性向上、型安全性 |
| スタイリング | Tailwind CSS | ユーティリティファースト、高速開発 |
| アニメーション | Framer Motion | 宣言的API、React統合 |
| 状態管理（補足） | Zustand | 軽量、シンプルなAPI |

### 4.2 バックエンド（Phase 2以降）
| 用途 | 技術 | 理由 |
|------|------|------|
| BaaS | Supabase | PostgreSQL、リアルタイム機能、無料枠大 |
| ストレージ | Cloudflare R2 | 低コスト、高速配信 |
| 認証 | Supabase Auth | ソーシャルログイン対応、無料枠 |
| Edge Functions（補足） | Supabase Edge Functions | サーバーレス、低レイテンシ |

### 4.3 AI/API
| 用途 | 技術 | コスト概算 |
|------|------|-----------|
| 画像生成 | Replicate API（SDXL + ControlNet） | $0.0023/画像 |
| 背景除去 | Clipdrop API | $0.02/画像 |
| チャット | Claude API（Haiku） | $0.25/1M tokens |

### 4.4 ホスティング・インフラ
| Phase | サービス | 理由 |
|-------|----------|------|
| MVP | Vercel（Hobby） | 無料、高速デプロイ |
| Phase 2 | Vercel（Pro） | Serverless Functions |
| CDN | Cloudflare（無料） | 高速配信、DDoS保護 |
| ドメイン | room-designer.ai | ブランディング |

### 4.5 開発ツール
- **エディタ**: Cursor（AI開発支援）
- **バージョン管理**: Git + GitHub
- **CI/CD**: GitHub Actions
- **デザイン**: Figma（ワイヤーフレーム）
- **プロジェクト管理（補足）**: GitHub Projects（カンバンボード）
- **ドキュメント（補足）**: Notion / GitHub Wiki

---

## 5. 画面設計・遷移フロー

### 5.1 画面一覧
| No. | 画面名 | パス | 説明 | MVP |
|-----|--------|------|------|-----|
| 1 | ランディングページ | / | サービス紹介、デモ動画 | ✓ |
| 2 | 写真アップロード | /upload | 部屋写真のアップロード | ✓ |
| 3 | スタイル選択 | /style | インテリアスタイル選択 | ✓ |
| 4 | エディター | /editor | 家具配置メイン画面 | ✓ |
| 5 | 完成・共有 | /complete | 保存・共有・ダウンロード | ✓ |
| 6 | マイページ | /mypage | 保存プロジェクト一覧 | ✓ |
| 7 | ギャラリー | /gallery | 他ユーザーの作品 | Phase 2 |
| 8 | 設定 | /settings | ユーザー設定（Phase 2） | Phase 2 |

### 5.2 ユーザーフロー
```
[ランディングページ /]
    ↓ 「始める」クリック
[Step 1: 写真アップロード /upload]
    ↓ 画像選択・プレビュー確認
    ↓ 「次へ」クリック
[Step 2: スタイル選択 /style]
    ↓ スタイルカードをクリック
    ↓ 「次へ」クリック
[Step 3: 家具配置エディター /editor]
    ├─ 家具をドラッグ&ドロップ
    ├─ 「AI提案」ボタンでAI配置（オプション）
    └─ 満足したら「完成」クリック
        ↓
[Step 4: 完成・共有 /complete]
    ├─ 保存 → [マイページ /mypage]
    ├─ 共有 → SNS/URL生成
    └─ ダウンロード → PNG/PDF

[マイページ /mypage]
    ├─ プロジェクト選択 → [エディター /editor/:id]
    ├─ プロジェクト削除
    └─ 新規作成 → [写真アップロード /upload]
```

### 5.3 エラー画面（補足）
| エラー種別 | 画面/表示 | 対応 |
|-----------|----------|------|
| 404 | /404 | カスタム404ページ |
| API エラー | モーダル | リトライボタン |
| オフライン | トースト | 接続待機メッセージ |
| ブラウザ非対応 | フルスクリーン | 推奨ブラウザ案内 |

---

## 6. データ設計

### 6.1 ローカルストレージ（MVP）
```javascript
// プロジェクトデータ構造
{
  id: "uuid-v4",
  name: "リビング改装案",
  createdAt: "2025-01-15T10:30:00Z",
  updatedAt: "2025-01-15T12:45:00Z",
  version: "1.0", // スキーマバージョン【補足】
  roomPhoto: {
    data: "base64_image_data",
    width: 1920,
    height: 1080,
    originalFileName: "living_room.jpg"
  },
  selectedStyles: ["scandinavian", "modern"], // 最大2つ
  roomSize: { // 【補足】
    width: 400,  // cm
    height: 300, // cm
    gridUnit: 40 // px
  },
  furniture: [
    {
      id: "furniture_001",
      type: "sofa",
      variant: "3-seater", // 【補足】
      position: { x: 120, y: 200 },
      rotation: 0,
      size: { width: 200, height: 90 }, // cm
      color: "#808080",
      zIndex: 1
    }
  ],
  canvasSettings: {
    gridSize: 40,
    showGrid: true,
    showRuler: true, // 【補足】
    zoom: 1.0,
    panOffset: { x: 0, y: 0 } // 【補足】
  },
  history: { // 【補足】Undo/Redo用
    past: [],
    future: []
  }
}
```

### 6.2 家具マスターデータ構造（補足）
```javascript
{
  id: "sofa_001",
  category: "living",
  type: "sofa",
  name: "3人掛けソファ",
  nameEn: "3-Seater Sofa",
  defaultSize: { width: 200, height: 90 },
  variants: [
    { id: "small", name: "2人掛け", size: { width: 140, height: 80 } },
    { id: "large", name: "L字型", size: { width: 260, height: 180 } }
  ],
  colors: ["#808080", "#3A3A3A", "#F5F5DC", "#8B7355"],
  styles: ["scandinavian", "modern", "industrial"],
  icon: "/furniture/sofa.svg",
  thumbnail: "/furniture/sofa_thumb.png"
}
```

### 6.3 データベース設計（Phase 2）
```sql
-- Users テーブル
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  display_name VARCHAR(100),
  avatar_url VARCHAR(500),
  plan VARCHAR(20) DEFAULT 'free', -- 'free', 'pro'
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Projects テーブル
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(200) NOT NULL,
  room_photo_url VARCHAR(500),
  styles VARCHAR(50)[], -- Array of style IDs
  room_width INTEGER, -- cm
  room_height INTEGER, -- cm
  is_public BOOLEAN DEFAULT false,
  share_token VARCHAR(50) UNIQUE, -- 共有用トークン【補足】
  likes_count INTEGER DEFAULT 0,
  views_count INTEGER DEFAULT 0, -- 【補足】
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Furniture Placements テーブル
CREATE TABLE furniture_placements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  furniture_type VARCHAR(50) NOT NULL,
  furniture_variant VARCHAR(50),
  position_x INTEGER NOT NULL,
  position_y INTEGER NOT NULL,
  rotation INTEGER DEFAULT 0,
  width INTEGER NOT NULL,
  height INTEGER NOT NULL,
  color VARCHAR(20),
  z_index INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Likes テーブル（Phase 3）
CREATE TABLE likes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(user_id, project_id)
);

-- インデックス【補足】
CREATE INDEX idx_projects_user_id ON projects(user_id);
CREATE INDEX idx_projects_is_public ON projects(is_public);
CREATE INDEX idx_furniture_project_id ON furniture_placements(project_id);
CREATE INDEX idx_likes_project_id ON likes(project_id);
```

---

## 7. UI/UXデザイン原則

### 7.1 デザインコンセプト
- **Brew Coffee風の洗練されたデザイン**: 温かみ、親しみやすさ、高品質感
- **どうぶつの森の楽しさ**: 直感的操作、ゲーム感覚、達成感

### 7.2 カラーパレット
```css
:root {
  --cream: #FFF8F0;      /* 背景ベース */
  --terracotta: #E8725D; /* アクセント・CTA */
  --sage: #A8B89F;       /* セカンダリー */
  --charcoal: #3A3A3A;   /* テキスト */
  --sand: #F4E4D7;       /* カード背景 */
  --mint: #C8E6D5;       /* 成功状態 */
  --peach: #FFD5C8;      /* ホバー状態 */
  /* ダークモード用【補足】 */
  --dark-bg: #1A1A1A;
  --dark-surface: #2A2A2A;
  --dark-text: #E0E0E0;
}
```

### 7.3 タイポグラフィ
| 要素 | フォント | サイズ | ウェイト |
|------|----------|--------|----------|
| H1 | Outfit / Noto Sans JP | 3.5rem (56px) | 700 |
| H2 | Outfit / Noto Sans JP | 2rem (32px) | 600 |
| H3 | Outfit / Noto Sans JP | 1.5rem (24px) | 600 |
| Body | Outfit / Noto Sans JP | 1rem (16px) | 400 |
| Small | Outfit / Noto Sans JP | 0.875rem (14px) | 400 |

### 7.4 アニメーション
| 要素 | アニメーション | Duration | Easing |
|------|---------------|----------|--------|
| ページ遷移 | Fade-in-up | 0.6s | ease-out |
| 家具配置 | Plop (scale bounce) | 0.4s | cubic-bezier(0.34, 1.56, 0.64, 1) |
| ホバー | Scale + shadow | 0.3s | ease |
| ボタンクリック | Scale down | 0.1s | ease |
| モーダル | Fade + scale | 0.3s | ease-out |

### 7.5 コンポーネント設計（補足）
| コンポーネント | 説明 | 使用画面 |
|---------------|------|----------|
| Button | Primary/Secondary/Ghost | 全画面 |
| Card | 家具/スタイル選択カード | Style, Editor |
| Modal | 確認/設定ダイアログ | 全画面 |
| Toast | 通知メッセージ | 全画面 |
| Tooltip | ヘルプテキスト | Editor |
| Sidebar | 折りたたみ可能なパネル | Editor |

---

## 8. 開発スケジュール

### Phase 1: MVP開発（2-3ヶ月）
| Week | タスク | 成果物 |
|------|--------|--------|
| 1-2 | 環境構築、基本画面実装 | プロジェクト構造、LP |
| 3-4 | 写真アップロード、スタイル選択 | Upload/Style画面 |
| 5-8 | 家具配置キャンバス | Editor画面コア機能 |
| 9-10 | AI提案機能（ルールベース） | AI提案機能 |
| 11-12 | 保存・共有、テスト | 全機能統合、バグ修正 |

### Phase 2: 機能拡張（3ヶ月）
| Month | タスク |
|-------|--------|
| 4 | AI画像生成統合、実家具アップロード |
| 5 | 3D表示機能、家具購入連携 |
| 6 | バックエンド構築、ユーザー認証 |

### Phase 3: コミュニティ・高度機能（3ヶ月）
| Month | タスク |
|-------|--------|
| 7-8 | ギャラリー、AR機能 |
| 9 | AIチャット、多言語対応 |

### Phase 4: スケール・マネタイズ（継続）
| Month | タスク |
|-------|--------|
| 10+ | プロ向け機能、有料プラン、SEO強化 |

---

## 9. 成功指標（KPI）

### 9.1 MVP段階
| 指標 | 目標値 | 計測方法 |
|------|--------|----------|
| MAU | 100人 | GA4 |
| 7日後リテンション | 30%以上 | GA4 Cohort |
| プロジェクト完成率 | 60%以上 | カスタムイベント |
| SNS共有率 | 20%以上 | カスタムイベント |
| FCP | 3秒以内 | Lighthouse |
| LCP | 2.5秒以内【補足】 | Lighthouse |

### 9.2 Phase 2以降
| 指標 | 目標値 |
|------|--------|
| MAU | 5,000人 |
| 有料転換率 | 5%（500人） |
| アフィリエイト収益 | ¥50,000/月 |
| NPS | 50以上 |

---

## 10. リスク管理

### 10.1 技術リスク
| リスク | 影響度 | 発生確率 | 対策 |
|--------|--------|----------|------|
| AI API費用の高騰 | 高 | 中 | キャッシング、代替API |
| 3D表示のパフォーマンス | 中 | 高 | 段階的読み込み、LOD |
| ブラウザ互換性 | 中 | 低 | Polyfill、フォールバック |
| LocalStorage容量不足 | 中 | 中 | 圧縮、IndexedDB移行 |

### 10.2 ビジネスリスク
| リスク | 影響度 | 発生確率 | 対策 |
|--------|--------|----------|------|
| 競合サービスの出現 | 高 | 高 | UX差別化、コミュニティ構築 |
| ユーザー獲得困難 | 高 | 中 | SEO、インフルエンサー連携 |
| 著作権問題（家具画像） | 中 | 低 | フリー素材、利用規約明記 |

---

## 11. マネタイズ戦略

### 11.1 収益モデル
| プラン | 価格 | 内容 |
|--------|------|------|
| Free | ¥0 | 基本機能、広告表示、3プロジェクト |
| Pro | ¥980/月 | 無制限保存、高解像度、広告非表示、優先AI |
| アフィリエイト | 3-5% | 家具購入リンク手数料 |
| B2Bライセンス | ¥50,000/月〜 | 不動産・家具メーカー向け |

### 11.2 目標収益（1年後）
| 収益源 | 計算 | 金額 |
|--------|------|------|
| Proプラン | 500人 × ¥980 | ¥490,000/月 |
| アフィリエイト | - | ¥50,000/月 |
| **合計** | | **¥540,000/月** |

---

## 12. 付録

### 12.1 参考サービス
| サービス名 | 特徴 | 参考ポイント |
|-----------|------|-------------|
| Planner 5D | 3D間取り作成 | 機能網羅性 |
| Roomstyler 3D | ブラウザベース | UX/UI |
| IKEA Place | AR家具配置 | AR実装 |
| Pinterest | インスピレーション共有 | コミュニティ設計 |

### 12.2 使用予定ライブラリ
| 用途 | ライブラリ | バージョン |
|------|-----------|-----------|
| Canvas操作 | Fabric.js | 5.x |
| アニメーション | Framer Motion | 10.x |
| 3D表示 | Three.js | 0.160+ |
| ドラッグ&ドロップ | @dnd-kit/core | 6.x |
| 状態管理 | Zustand | 4.x |
| 日付処理 | date-fns | 3.x |

### 12.3 ユーザーフィードバック収集
| 方法 | ツール | 頻度 |
|------|--------|------|
| ヒートマップ | Hotjar | 常時 |
| アンケート | Typeform | 月次 |
| ユーザーインタビュー | Zoom | 月5-10人 |
| アナリティクス | GA4 | 常時 |
| エラートラッキング | Sentry | 常時 |

---

## 13. 用語集（補足）

| 用語 | 説明 |
|------|------|
| MVP | Minimum Viable Product（最小限の実用製品） |
| FCP | First Contentful Paint（最初のコンテンツ描画） |
| LCP | Largest Contentful Paint（最大コンテンツ描画） |
| BaaS | Backend as a Service |
| PWA | Progressive Web App |
| LOD | Level of Detail（詳細度レベル） |
| NPS | Net Promoter Score（推奨度指標） |

---

## 14. 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|----------|--------|
| 1.0 | 2025-01-15 | 初版作成 | - |
| 1.1 | 2025-XX-XX | 補足事項追加（アーキテクチャ設計時） | - |

---

**ドキュメント終了**
