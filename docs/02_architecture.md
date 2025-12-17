# Room Designer AI アーキテクチャ設計書

## 1. 概要

本ドキュメントは、Room Designer AI のシステムアーキテクチャを定義します。個人開発・低コスト・運用簡易性を重視した設計となっています。

---

## 2. 技術スタック

### MVP Phase（Phase 1）

| レイヤー | 技術 | 補足 |
|---------|------|------|
| **フロントエンド** | Vanilla JavaScript + HTML5 Canvas | React移行準備のためモジュール分割 |
| **スタイリング** | Tailwind CSS | CDN利用、ビルド不要 |
| **アニメーション** | CSS Animations + GSAP (軽量版) | 必要最小限 |
| **データ永続化** | LocalStorage + IndexedDB | 画像はIndexedDBに保存 |
| **AI処理** | ルールベースアルゴリズム（クライアントサイド） | サーバー不要 |
| **ホスティング** | Vercel (Hobby Plan) | 無料枠 |
| **CDN** | Cloudflare (無料) | 静的アセット配信 |
| **アナリティクス** | Google Analytics 4 | 無料 |
| **エラー監視** | Sentry (無料枠) | 月5,000イベント |

### Phase 2以降

| レイヤー | 技術 | 補足 |
|---------|------|------|
| **フロントエンド** | React 18 + TypeScript | Vite使用 |
| **状態管理** | Zustand | 軽量、シンプル |
| **バックエンド** | Supabase (BaaS) | PostgreSQL + Auth + Storage |
| **AI画像生成** | Replicate API | SDXL + ControlNet |
| **背景除去** | Clipdrop API | Remove Background |
| **3D表示** | Three.js (React Three Fiber) | WebGL |
| **ホスティング** | Vercel (Pro Plan) | Edge Functions |

---

## 3. システム構成図

### 3.1 MVP Phase アーキテクチャ

```mermaid
graph TB
    subgraph "Client (Browser)"
        UI[UI Layer<br/>HTML/CSS/Tailwind]
        JS[JavaScript Modules]
        Canvas[HTML5 Canvas<br/>Fabric.js]
        Storage[(LocalStorage<br/>+ IndexedDB)]
    end
    
    subgraph "Static Hosting"
        Vercel[Vercel<br/>Static Site]
        CF[Cloudflare CDN]
    end
    
    subgraph "External Services"
        GA[Google Analytics 4]
        Sentry[Sentry<br/>Error Tracking]
    end
    
    User((User)) --> CF
    CF --> Vercel
    Vercel --> UI
    UI --> JS
    JS --> Canvas
    JS --> Storage
    JS --> GA
    JS --> Sentry
    
    style User fill:#E8725D,color:#fff
    style Storage fill:#A8B89F,color:#fff
    style Vercel fill:#000,color:#fff
    style CF fill:#F6821F,color:#fff
```

### 3.2 Phase 2 アーキテクチャ

```mermaid
graph TB
    subgraph "Client (Browser)"
        React[React 18 + TypeScript]
        Zustand[Zustand<br/>State Management]
        Canvas2[Canvas / Three.js]
    end
    
    subgraph "Edge Layer"
        Vercel2[Vercel<br/>Edge Functions]
    end
    
    subgraph "Backend (Supabase)"
        Auth[Supabase Auth]
        DB[(PostgreSQL)]
        Storage2[Supabase Storage<br/>/ Cloudflare R2]
        Edge[Edge Functions]
    end
    
    subgraph "AI Services"
        Replicate[Replicate API<br/>SDXL + ControlNet]
        Clipdrop[Clipdrop API<br/>Background Removal]
    end
    
    subgraph "Monitoring"
        GA2[Google Analytics 4]
        Sentry2[Sentry]
    end
    
    User2((User)) --> Vercel2
    Vercel2 --> React
    React --> Zustand
    React --> Canvas2
    React --> Auth
    Auth --> DB
    React --> Storage2
    Vercel2 --> Edge
    Edge --> Replicate
    Edge --> Clipdrop
    React --> GA2
    React --> Sentry2
    
    style User2 fill:#E8725D,color:#fff
    style DB fill:#A8B89F,color:#fff
    style Replicate fill:#7C3AED,color:#fff
    style Clipdrop fill:#3B82F6,color:#fff
```

### 3.3 データフロー図

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant LS as LocalStorage
    participant IDB as IndexedDB
    participant API as AI API (Phase 2)
    participant DB as Supabase (Phase 2)
    
    Note over U,DB: MVP Phase - クライアントサイドのみ
    
    U->>UI: 1. 部屋写真アップロード
    UI->>IDB: 画像をBase64で保存
    IDB-->>UI: 保存完了
    
    U->>UI: 2. スタイル選択
    UI->>LS: スタイル設定保存
    
    U->>UI: 3. 家具配置
    UI->>UI: Canvas操作
    UI->>LS: 配置データ保存
    
    U->>UI: 4. AI提案リクエスト
    UI->>UI: ルールベース計算
    UI-->>U: 提案表示
    
    U->>UI: 5. プロジェクト保存
    UI->>LS: メタデータ保存
    UI->>IDB: 画像データ保存
    
    Note over U,DB: Phase 2以降 - サーバーサイド追加
    
    U->>UI: ログイン
    UI->>DB: 認証
    DB-->>UI: JWT Token
    
    U->>UI: AI画像生成リクエスト
    UI->>API: 画像生成API呼び出し
    API-->>UI: 生成画像
    UI->>DB: 画像をストレージに保存
```

---

## 4. モジュール構成

### 4.1 MVP Phase ディレクトリ構造

```
room-designer/
├── index.html                 # ランディングページ
├── upload.html               # 写真アップロード
├── style.html                # スタイル選択
├── editor.html               # エディターメイン
├── complete.html             # 完成・共有
├── mypage.html               # マイページ
│
├── css/
│   ├── main.css              # メインスタイル（Tailwind拡張）
│   └── editor.css            # エディター専用スタイル
│
├── js/
│   ├── core/
│   │   ├── app.js            # アプリケーション初期化
│   │   ├── router.js         # 簡易ルーティング（SPA化準備）
│   │   └── storage.js        # LocalStorage/IndexedDB管理
│   │
│   ├── modules/
│   │   ├── upload.js         # アップロード機能
│   │   ├── style-selector.js # スタイル選択機能
│   │   ├── canvas-editor.js  # キャンバス操作（Fabric.js）
│   │   ├── furniture-lib.js  # 家具ライブラリ管理
│   │   ├── ai-suggest.js     # AI提案（ルールベース）
│   │   ├── export.js         # エクスポート機能
│   │   └── share.js          # 共有機能
│   │
│   ├── utils/
│   │   ├── image-utils.js    # 画像処理ユーティリティ
│   │   ├── dom-utils.js      # DOM操作ヘルパー
│   │   └── analytics.js      # GA4イベント送信
│   │
│   └── data/
│       ├── furniture-data.js # 家具マスターデータ
│       └── style-data.js     # スタイルマスターデータ
│
├── assets/
│   ├── images/
│   │   ├── furniture/        # 家具SVG/PNG
│   │   ├── styles/           # スタイルサムネイル
│   │   └── ui/               # UIアイコン
│   │
│   └── fonts/                # Webフォント
│
├── vendor/                   # サードパーティライブラリ（CDNフォールバック）
│   ├── fabric.min.js
│   └── gsap.min.js
│
└── docs/                     # ドキュメント
    ├── 01_requirements.md
    ├── 02_architecture.md
    └── ...
```

### 4.2 Phase 2 ディレクトリ構造（React）

```
room-designer/
├── src/
│   ├── components/
│   │   ├── common/           # 共通コンポーネント
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── Toast.tsx
│   │   │
│   │   ├── layout/           # レイアウトコンポーネント
│   │   │   ├── Header.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Footer.tsx
│   │   │
│   │   ├── upload/           # アップロード関連
│   │   │   ├── UploadZone.tsx
│   │   │   └── ImagePreview.tsx
│   │   │
│   │   ├── style/            # スタイル選択関連
│   │   │   ├── StyleCard.tsx
│   │   │   └── StyleGrid.tsx
│   │   │
│   │   ├── editor/           # エディター関連
│   │   │   ├── Canvas.tsx
│   │   │   ├── FurniturePalette.tsx
│   │   │   ├── PropertyPanel.tsx
│   │   │   └── Toolbar.tsx
│   │   │
│   │   └── share/            # 共有関連
│   │       ├── ShareModal.tsx
│   │       └── ExportOptions.tsx
│   │
│   ├── pages/                # ページコンポーネント
│   │   ├── Landing.tsx
│   │   ├── Upload.tsx
│   │   ├── StyleSelect.tsx
│   │   ├── Editor.tsx
│   │   ├── Complete.tsx
│   │   └── MyPage.tsx
│   │
│   ├── hooks/                # カスタムフック
│   │   ├── useCanvas.ts
│   │   ├── useStorage.ts
│   │   ├── useAISuggest.ts
│   │   └── useAuth.ts
│   │
│   ├── stores/               # Zustand ストア
│   │   ├── projectStore.ts
│   │   ├── editorStore.ts
│   │   └── userStore.ts
│   │
│   ├── services/             # API/外部サービス
│   │   ├── supabase.ts
│   │   ├── replicate.ts
│   │   └── analytics.ts
│   │
│   ├── utils/                # ユーティリティ
│   │   ├── imageUtils.ts
│   │   └── canvasUtils.ts
│   │
│   ├── types/                # TypeScript型定義
│   │   ├── furniture.ts
│   │   ├── project.ts
│   │   └── style.ts
│   │
│   └── data/                 # 静的データ
│       ├── furnitureData.ts
│       └── styleData.ts
│
├── public/
│   └── assets/
│
├── supabase/                 # Supabase設定
│   ├── migrations/
│   └── functions/
│
└── vite.config.ts
```

---

## 5. 選択理由

### 5.1 フロントエンド技術

| 技術 | 選択理由 |
|------|----------|
| **Vanilla JS (MVP)** | ビルド不要、学習コスト低、高速な初期開発。Cursorでのコード生成に適している |
| **React (Phase 2)** | コンポーネント再利用性、大規模アプリ対応、エコシステムの充実 |
| **TypeScript** | 型安全性、IDE補完、保守性向上 |
| **Tailwind CSS** | ユーティリティファースト、カスタマイズ容易、ファイルサイズ最適化 |
| **Fabric.js** | Canvas操作に特化、オブジェクト管理、イベントハンドリングが容易 |
| **Zustand** | 軽量（1KB）、シンプルAPI、Reduxより学習コスト低 |

### 5.2 バックエンド技術

| 技術 | 選択理由 |
|------|----------|
| **Supabase** | PostgreSQL、認証、ストレージが統合。無料枠大（500MB DB、1GB Storage） |
| **Vercel** | 静的サイト無料、Edge Functions対応、GitHub連携でCI/CD自動化 |
| **Cloudflare R2** | S3互換、エグレス無料、低コスト（$0.015/GB/月） |

### 5.3 AI/外部サービス

| 技術 | 選択理由 |
|------|----------|
| **Replicate API** | 多様なモデル利用可能、従量課金、SDKが充実 |
| **Clipdrop API** | 背景除去精度高い、API料金明確 |
| **ルールベースAI (MVP)** | 外部API不要、コスト0、即時応答 |

---

## 6. 初期コスト（月額）

### 6.1 MVP Phase（〜1,000ユーザー）

| サービス | プラン | 月額 | 備考 |
|----------|--------|------|------|
| Vercel | Hobby (無料) | $0 | 100GB帯域幅/月 |
| Cloudflare | Free | $0 | CDN、DDoS保護 |
| Google Analytics 4 | Free | $0 | - |
| Sentry | Free | $0 | 5,000イベント/月 |
| ドメイン (room-designer.ai) | - | $3 | 年額約$35を月割 |
| **合計** | | **$3/月** | |

### 6.2 Phase 2（1,000〜5,000ユーザー）

| サービス | プラン | 月額 | 備考 |
|----------|--------|------|------|
| Vercel | Pro | $20 | 1TB帯域幅/月 |
| Supabase | Free | $0 | 500MB DB、1GB Storage |
| Cloudflare R2 | 従量課金 | $5 | 〜300GB Storage |
| Replicate API | 従量課金 | $30 | 〜13,000画像生成 |
| Clipdrop API | 従量課金 | $10 | 〜500画像処理 |
| Sentry | Team | $26 | 50,000イベント/月 |
| ドメイン | - | $3 | |
| **合計** | | **$94/月** | |

### 6.3 Phase 3（5,000〜10,000ユーザー）

| サービス | プラン | 月額 | 備考 |
|----------|--------|------|------|
| Vercel | Pro | $20 | |
| Supabase | Pro | $25 | 8GB DB、100GB Storage |
| Cloudflare R2 | 従量課金 | $15 | 〜1TB Storage |
| Replicate API | 従量課金 | $100 | 〜43,000画像生成 |
| Clipdrop API | 従量課金 | $30 | 〜1,500画像処理 |
| Sentry | Team | $26 | |
| ドメイン | - | $3 | |
| **合計** | | **$219/月** | |

---

## 7. セキュリティアーキテクチャ

### 7.1 認証フロー（Phase 2）

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant Auth as Supabase Auth
    participant API as Edge Functions
    participant DB as Database
    
    U->>FE: 1. ログインボタンクリック
    FE->>Auth: 2. signInWithOAuth (Google/Twitter)
    Auth->>Auth: 3. OAuth認証
    Auth-->>FE: 4. JWT Token
    FE->>FE: 5. Token保存 (httpOnly Cookie)
    
    U->>FE: 6. 保護されたリソース要求
    FE->>API: 7. Request + Token
    API->>Auth: 8. Token検証
    Auth-->>API: 9. User Info
    API->>DB: 10. データ取得
    DB-->>API: 11. データ
    API-->>FE: 12. Response
    FE-->>U: 13. 表示
```

### 7.2 セキュリティ対策

| 脅威 | 対策 |
|------|------|
| **XSS** | DOMPurify でサニタイズ、CSP ヘッダー設定 |
| **CSRF** | SameSite Cookie、Origin 検証 |
| **SQLインジェクション** | Supabase RLS、パラメータバインド |
| **APIキー漏洩** | 環境変数、Edge Functions経由 |
| **画像アップロード攻撃** | ファイルタイプ検証、サイズ制限、ウイルススキャン（Phase 3） |

### 7.3 Content Security Policy (CSP)

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline' https://cdn.tailwindcss.com https://cdnjs.cloudflare.com;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  img-src 'self' data: blob: https://*.supabase.co https://*.cloudflare.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://*.supabase.co https://api.replicate.com https://clipdrop.co;
  frame-ancestors 'none';
```

---

## 8. スケーラビリティ設計

### 8.1 フロントエンド最適化

| 施策 | 効果 | 実装Phase |
|------|------|-----------|
| **コード分割** | 初期読み込み高速化 | Phase 2 |
| **画像遅延読み込み** | LCP改善 | MVP |
| **Service Worker** | オフライン対応、キャッシュ | Phase 2 |
| **WebP変換** | 画像サイズ30%削減 | MVP |
| **CDNキャッシュ** | レスポンス高速化 | MVP |

### 8.2 バックエンド最適化

| 施策 | 効果 | 実装Phase |
|------|------|-----------|
| **Edge Functions** | レイテンシ削減 | Phase 2 |
| **DB インデックス** | クエリ高速化 | Phase 2 |
| **画像リサイズ** | ストレージ削減 | Phase 2 |
| **APIレート制限** | 過負荷防止 | Phase 2 |
| **Redis キャッシュ** | DB負荷軽減 | Phase 3 |

### 8.3 スケールアップパス

```mermaid
graph LR
    subgraph "MVP: 〜1,000 Users"
        A[Static Site<br/>LocalStorage]
    end
    
    subgraph "Phase 2: 〜5,000 Users"
        B[Vercel Pro<br/>Supabase Free]
    end
    
    subgraph "Phase 3: 〜10,000 Users"
        C[Vercel Pro<br/>Supabase Pro<br/>Redis Cache]
    end
    
    subgraph "Phase 4: 10,000+ Users"
        D[Multi-region<br/>CDN Optimization<br/>Dedicated DB]
    end
    
    A --> B --> C --> D
    
    style A fill:#C8E6D5
    style B fill:#A8B89F
    style C fill:#F4E4D7
    style D fill:#E8725D,color:#fff
```

---

## 9. 監視・運用設計

### 9.1 監視項目

| カテゴリ | 項目 | ツール | アラート条件 |
|----------|------|--------|-------------|
| **パフォーマンス** | FCP, LCP, CLS | Vercel Analytics | LCP > 4秒 |
| **エラー** | JS例外、APIエラー | Sentry | エラー率 > 1% |
| **可用性** | サイト死活監視 | UptimeRobot (無料) | ダウン検知 |
| **利用状況** | PV, セッション, 離脱率 | GA4 | - |
| **インフラ** | 帯域幅、DB使用量 | Vercel/Supabase Dashboard | 80%到達 |

### 9.2 ログ設計

```javascript
// ログレベル定義
const LOG_LEVELS = {
  ERROR: 0,   // システムエラー、例外
  WARN: 1,    // 警告（回復可能なエラー）
  INFO: 2,    // 重要なビジネスイベント
  DEBUG: 3    // 開発用詳細ログ
};

// ログフォーマット
{
  timestamp: "2025-01-15T10:30:00Z",
  level: "INFO",
  event: "project_created",
  userId: "user_xxx",  // ハッシュ化
  sessionId: "sess_xxx",
  data: {
    projectId: "proj_xxx",
    style: "scandinavian",
    furnitureCount: 5
  },
  userAgent: "Mozilla/5.0...",
  duration: 1250  // ms
}
```

### 9.3 バックアップ戦略

| 対象 | 方法 | 頻度 | 保持期間 |
|------|------|------|----------|
| Supabase DB | 自動バックアップ | 日次 | 7日 (Free) / 30日 (Pro) |
| ユーザー画像 | R2 バージョニング | 都度 | 30日 |
| 設定ファイル | GitHub | 都度 | 無期限 |
| LocalStorageデータ | エクスポート機能（ユーザー操作） | 任意 | ユーザー管理 |

---

## 10. 開発・デプロイフロー

### 10.1 ブランチ戦略

```
main (本番)
  └── develop (開発)
       ├── feature/xxx (機能開発)
       ├── fix/xxx (バグ修正)
       └── hotfix/xxx (緊急修正) → main に直接マージ
```

### 10.2 CI/CD パイプライン

```mermaid
graph LR
    subgraph "Development"
        A[Push to<br/>feature/*]
    end
    
    subgraph "CI (GitHub Actions)"
        B[Lint &<br/>Format Check]
        C[Unit Tests]
        D[Build Test]
    end
    
    subgraph "Preview"
        E[Vercel<br/>Preview Deploy]
    end
    
    subgraph "Production"
        F[Merge to<br/>main]
        G[Vercel<br/>Production Deploy]
    end
    
    A --> B --> C --> D --> E
    E --> F --> G
    
    style A fill:#A8B89F
    style G fill:#E8725D,color:#fff
```

### 10.3 GitHub Actions ワークフロー

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
```

---

## 11. 外部サービス連携

### 11.1 API連携一覧

| サービス | 用途 | 認証方式 | レート制限 |
|----------|------|----------|-----------|
| Replicate | AI画像生成 | API Key | 100 req/min |
| Clipdrop | 背景除去 | API Key | 100 req/min |
| Supabase | データベース、認証 | JWT | 無制限 (Free) |
| Google Analytics | 分析 | Measurement ID | 無制限 |
| Sentry | エラー監視 | DSN | 5,000 events/month (Free) |

### 11.2 API Key 管理

```
# .env.local (ローカル開発)
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=xxx
VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX
VITE_SENTRY_DSN=https://xxx@sentry.io/xxx

# Vercel 環境変数 (本番) - Edge Functions 用
REPLICATE_API_KEY=xxx
CLIPDROP_API_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx  # サーバーサイドのみ
```

---

## 12. 障害対応計画

### 12.1 障害レベル定義

| レベル | 定義 | 対応時間目標 |
|--------|------|-------------|
| **Critical** | 全サービス停止 | 1時間以内 |
| **High** | 主要機能停止（エディター不可） | 4時間以内 |
| **Medium** | 一部機能停止（AI提案不可など） | 24時間以内 |
| **Low** | 軽微な不具合 | 1週間以内 |

### 12.2 障害時対応フロー

```mermaid
graph TD
    A[障害検知<br/>Sentry/UptimeRobot] --> B{レベル判定}
    B -->|Critical/High| C[即座に調査開始]
    B -->|Medium/Low| D[通常対応キューへ]
    
    C --> E[原因特定]
    E --> F{復旧可能?}
    F -->|Yes| G[修正・デプロイ]
    F -->|No| H[ロールバック]
    
    G --> I[動作確認]
    H --> I
    I --> J[ポストモーテム作成]
    
    style A fill:#E8725D,color:#fff
    style J fill:#C8E6D5
```

### 12.3 ロールバック手順

```bash
# Vercel でのロールバック
# 1. Vercel Dashboard > Deployments
# 2. 以前の成功したデプロイを選択
# 3. "Promote to Production" をクリック

# または CLI
vercel rollback [deployment-url]
```

---

## 13. 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|----------|--------|
| 1.0 | 2025-01-15 | 初版作成 | - |

---

**ドキュメント終了**
