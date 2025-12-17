# Room Designer AI API設計書

## 1. 概要

本ドキュメントは、Room Designer AI のAPI設計を定義します。

### 1.1 Phase別API構成

| Phase | API構成 | 説明 |
|-------|---------|------|
| MVP | クライアントサイドのみ | LocalStorage/IndexedDB操作 |
| Phase 2+ | Supabase + Edge Functions | REST API + リアルタイム |

### 1.2 ベースURL

```
# 開発環境
https://localhost:3000/api

# 本番環境
https://api.room-designer.ai/v1

# Supabase
https://<project-id>.supabase.co
```

---

## 2. MVP Phase API（クライアントサイド）

MVPではサーバーサイドAPIは不要です。代わりにクライアントサイドのモジュールAPIを定義します。

### 2.1 Storage Module API

```javascript
// storage.js

/**
 * プロジェクト操作
 */
const ProjectAPI = {
  /**
   * プロジェクト一覧取得
   * @returns {Promise<Project[]>}
   */
  async getAll() {},
  
  /**
   * プロジェクト取得
   * @param {string} id
   * @returns {Promise<Project|null>}
   */
  async getById(id) {},
  
  /**
   * プロジェクト作成
   * @param {ProjectInput} data
   * @returns {Promise<Project>}
   */
  async create(data) {},
  
  /**
   * プロジェクト更新
   * @param {string} id
   * @param {Partial<ProjectInput>} data
   * @returns {Promise<Project>}
   */
  async update(id, data) {},
  
  /**
   * プロジェクト削除
   * @param {string} id
   * @returns {Promise<boolean>}
   */
  async delete(id) {},
  
  /**
   * プロジェクト複製
   * @param {string} id
   * @returns {Promise<Project>}
   */
  async duplicate(id) {}
};

/**
 * 画像操作
 */
const ImageAPI = {
  /**
   * 画像保存
   * @param {ImageInput} data
   * @returns {Promise<Image>}
   */
  async save(data) {},
  
  /**
   * 画像取得
   * @param {string} id
   * @returns {Promise<Image|null>}
   */
  async getById(id) {},
  
  /**
   * 画像削除
   * @param {string} id
   * @returns {Promise<boolean>}
   */
  async delete(id) {}
};
```

### 2.2 型定義

```typescript
// types.ts

interface Project {
  id: string;
  version: string;
  name: string;
  room: {
    photoId: string | null;
    width: number;
    height: number;
    shape: 'rectangle' | 'L-shape' | 'custom';
  };
  styles: string[];
  furniture: Furniture[];
  canvas: CanvasSettings;
  history: {
    past: ProjectState[];
    future: ProjectState[];
  };
  createdAt: string;
  updatedAt: string;
}

interface ProjectInput {
  name: string;
  room?: Partial<Project['room']>;
  styles?: string[];
  furniture?: Furniture[];
  canvas?: Partial<CanvasSettings>;
}

interface Furniture {
  id: string;
  type: string;
  variant?: string;
  position: { x: number; y: number };
  rotation: number;
  size: { width: number; height: number };
  color: string;
  zIndex: number;
  locked: boolean;
  visible: boolean;
}

interface CanvasSettings {
  gridSize: number;
  showGrid: boolean;
  showRuler: boolean;
  zoom: number;
  panOffset: { x: number; y: number };
  backgroundColor: string;
}

interface Image {
  id: string;
  projectId: string;
  type: 'room_photo' | 'thumbnail' | 'export';
  data: string; // Base64
  originalFileName: string;
  mimeType: string;
  width: number;
  height: number;
  size: number;
  createdAt: string;
}
```

---

## 3. Phase 2+ REST API

### 3.1 認証

#### POST /auth/signup
ユーザー登録

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response: 201 Created**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "created_at": "2025-01-15T10:30:00Z"
  },
  "session": {
    "access_token": "eyJhbG...",
    "refresh_token": "eyJhbG...",
    "expires_at": 1705312200
  }
}
```

#### POST /auth/login
ログイン

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response: 200 OK**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  },
  "session": {
    "access_token": "eyJhbG...",
    "refresh_token": "eyJhbG...",
    "expires_at": 1705312200
  }
}
```

#### POST /auth/logout
ログアウト

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response: 200 OK**
```json
{
  "message": "Logged out successfully"
}
```

#### POST /auth/refresh
トークンリフレッシュ

**Request:**
```json
{
  "refresh_token": "eyJhbG..."
}
```

**Response: 200 OK**
```json
{
  "access_token": "eyJhbG...",
  "refresh_token": "eyJhbG...",
  "expires_at": 1705312200
}
```

#### POST /auth/oauth/{provider}
OAuth認証（Google, Twitter）

**Path Parameters:**
- `provider`: `google` | `twitter`

**Response: 302 Redirect**
OAuth認証画面にリダイレクト

---

### 3.2 ユーザー

#### GET /users/me
現在のユーザー情報取得

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response: 200 OK**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "display_name": "田中太郎",
  "avatar_url": "https://...",
  "plan": "free",
  "preferences": {
    "theme": "light",
    "language": "ja"
  },
  "created_at": "2025-01-15T10:30:00Z"
}
```

#### PATCH /users/me
ユーザー情報更新

**Request:**
```json
{
  "display_name": "田中太郎",
  "preferences": {
    "theme": "dark"
  }
}
```

**Response: 200 OK**
```json
{
  "id": "uuid",
  "display_name": "田中太郎",
  "preferences": {
    "theme": "dark",
    "language": "ja"
  },
  "updated_at": "2025-01-15T12:00:00Z"
}
```

---

### 3.3 プロジェクト

#### GET /projects
プロジェクト一覧取得

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
| パラメータ | 型 | デフォルト | 説明 |
|-----------|---|-----------|------|
| page | number | 1 | ページ番号 |
| limit | number | 20 | 1ページあたりの件数 |
| sort | string | created_at | ソート項目 |
| order | string | desc | ソート順序 |

**Response: 200 OK**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "リビング改装案",
      "styles": ["scandinavian", "modern"],
      "furniture_count": 8,
      "thumbnail_url": "https://...",
      "is_public": false,
      "likes_count": 0,
      "created_at": "2025-01-15T10:30:00Z",
      "updated_at": "2025-01-15T12:45:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 5,
    "total_pages": 1
  }
}
```

#### GET /projects/:id
プロジェクト詳細取得

**Response: 200 OK**
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "name": "リビング改装案",
  "room": {
    "width": 400,
    "height": 300,
    "shape": "rectangle",
    "photo_url": "https://..."
  },
  "styles": ["scandinavian", "modern"],
  "furniture": [
    {
      "id": "uuid",
      "furniture_id": "sofa_001",
      "variant": "3-seater",
      "position": { "x": 120, "y": 200 },
      "rotation": 0,
      "size": { "width": 200, "height": 90 },
      "color": "#808080",
      "z_index": 1
    }
  ],
  "canvas_settings": {
    "gridSize": 40,
    "showGrid": true,
    "zoom": 1.0
  },
  "is_public": false,
  "share_token": null,
  "likes_count": 0,
  "views_count": 10,
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-01-15T12:45:00Z"
}
```

#### POST /projects
プロジェクト作成

**Request:**
```json
{
  "name": "新しいプロジェクト",
  "room": {
    "width": 400,
    "height": 300,
    "shape": "rectangle"
  },
  "styles": ["scandinavian"]
}
```

**Response: 201 Created**
```json
{
  "id": "uuid",
  "name": "新しいプロジェクト",
  "created_at": "2025-01-15T10:30:00Z"
}
```

#### PUT /projects/:id
プロジェクト更新

**Request:**
```json
{
  "name": "リビング改装案（修正版）",
  "styles": ["scandinavian", "modern"],
  "furniture": [...],
  "canvas_settings": {...}
}
```

**Response: 200 OK**
```json
{
  "id": "uuid",
  "name": "リビング改装案（修正版）",
  "updated_at": "2025-01-15T14:00:00Z"
}
```

#### DELETE /projects/:id
プロジェクト削除

**Response: 204 No Content**

#### POST /projects/:id/duplicate
プロジェクト複製

**Response: 201 Created**
```json
{
  "id": "new-uuid",
  "name": "リビング改装案 (コピー)",
  "created_at": "2025-01-15T15:00:00Z"
}
```

#### POST /projects/:id/share
共有URL生成

**Request:**
```json
{
  "is_public": true
}
```

**Response: 200 OK**
```json
{
  "share_token": "abc123xyz",
  "share_url": "https://room-designer.ai/s/abc123xyz",
  "is_public": true
}
```

#### GET /projects/shared/:token
共有プロジェクト取得（認証不要）

**Response: 200 OK**
```json
{
  "id": "uuid",
  "name": "リビング改装案",
  "author": {
    "display_name": "田中太郎",
    "avatar_url": "https://..."
  },
  "styles": ["scandinavian"],
  "furniture": [...],
  "likes_count": 15
}
```

---

### 3.4 家具配置

#### PUT /projects/:id/furniture
家具配置一括更新

**Request:**
```json
{
  "furniture": [
    {
      "furniture_id": "sofa_001",
      "variant": "3-seater",
      "position": { "x": 120, "y": 200 },
      "rotation": 0,
      "size": { "width": 200, "height": 90 },
      "color": "#808080",
      "z_index": 1
    }
  ]
}
```

**Response: 200 OK**
```json
{
  "furniture_count": 5,
  "updated_at": "2025-01-15T14:00:00Z"
}
```

---

### 3.5 画像

#### POST /projects/:id/images
画像アップロード

**Request: multipart/form-data**
```
file: <binary>
type: room_photo
```

**Response: 201 Created**
```json
{
  "id": "uuid",
  "type": "room_photo",
  "url": "https://...",
  "width": 1920,
  "height": 1080,
  "size_bytes": 1048576
}
```

#### DELETE /projects/:id/images/:imageId
画像削除

**Response: 204 No Content**

---

### 3.6 いいね

#### POST /projects/:id/like
いいね追加

**Response: 201 Created**
```json
{
  "likes_count": 16
}
```

#### DELETE /projects/:id/like
いいね取消

**Response: 200 OK**
```json
{
  "likes_count": 15
}
```

---

### 3.7 ギャラリー（公開プロジェクト）

#### GET /gallery
公開プロジェクト一覧

**Query Parameters:**
| パラメータ | 型 | デフォルト | 説明 |
|-----------|---|-----------|------|
| page | number | 1 | ページ番号 |
| limit | number | 20 | 件数 |
| sort | string | popular | popular / recent |
| style | string | - | スタイルフィルター |

**Response: 200 OK**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "北欧風リビング",
      "author": {
        "display_name": "山田花子",
        "avatar_url": "https://..."
      },
      "styles": ["scandinavian"],
      "thumbnail_url": "https://...",
      "likes_count": 125,
      "views_count": 1500,
      "created_at": "2025-01-10T09:00:00Z"
    }
  ],
  "pagination": {...}
}
```

---

### 3.8 マスターデータ

#### GET /master/styles
スタイル一覧

**Response: 200 OK**
```json
{
  "data": [
    {
      "id": "scandinavian",
      "name_ja": "北欧",
      "name_en": "Scandinavian",
      "description_ja": "シンプルで機能的...",
      "colors": ["#FFFFFF", "#F5F5DC"],
      "keywords": ["シンプル", "ナチュラル"],
      "thumbnail_url": "https://..."
    }
  ]
}
```

#### GET /master/furniture
家具一覧

**Query Parameters:**
| パラメータ | 型 | 説明 |
|-----------|---|------|
| category | string | カテゴリフィルター |
| style | string | スタイルフィルター |

**Response: 200 OK**
```json
{
  "data": [
    {
      "id": "sofa_001",
      "category": "living",
      "type": "sofa",
      "name_ja": "3人掛けソファ",
      "name_en": "3-Seater Sofa",
      "default_size": { "width": 200, "height": 90 },
      "variants": [...],
      "colors": ["#808080", "#3A3A3A"],
      "styles": ["scandinavian", "modern"],
      "icon_url": "https://...",
      "thumbnail_url": "https://..."
    }
  ]
}
```

---

### 3.9 AI機能（Edge Functions）

#### POST /ai/suggest
AI配置提案

**Request:**
```json
{
  "room": {
    "width": 400,
    "height": 300,
    "shape": "rectangle"
  },
  "styles": ["scandinavian"],
  "furniture": [
    { "furniture_id": "sofa_001" },
    { "furniture_id": "table_001" },
    { "furniture_id": "plant_001" }
  ]
}
```

**Response: 200 OK**
```json
{
  "suggestions": [
    {
      "id": "suggestion_1",
      "name": "バランス重視配置",
      "description": "動線を確保しつつ、シンメトリーな配置",
      "furniture": [
        {
          "furniture_id": "sofa_001",
          "position": { "x": 100, "y": 150 },
          "rotation": 0
        }
      ],
      "score": 0.92
    },
    {
      "id": "suggestion_2",
      "name": "コンパクト配置",
      "description": "壁寄せでスペースを最大活用",
      "furniture": [...],
      "score": 0.88
    },
    {
      "id": "suggestion_3",
      "name": "リラックス重視",
      "description": "窓際にソファを配置した開放的なレイアウト",
      "furniture": [...],
      "score": 0.85
    }
  ]
}
```

#### POST /ai/generate-image（Phase 2）
AI画像生成

**Request:**
```json
{
  "project_id": "uuid",
  "prompt": "北欧風のリビングルーム",
  "style": "scandinavian"
}
```

**Response: 200 OK**
```json
{
  "image_url": "https://...",
  "generation_id": "uuid"
}
```

#### POST /ai/remove-background（Phase 2）
背景除去

**Request: multipart/form-data**
```
file: <binary>
```

**Response: 200 OK**
```json
{
  "image_url": "https://...",
  "original_size": { "width": 800, "height": 600 }
}
```

---

## 4. エラーレスポンス

### 4.1 エラーフォーマット

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {
      "field": "追加情報"
    }
  }
}
```

### 4.2 エラーコード一覧

| HTTPステータス | コード | 説明 |
|---------------|--------|------|
| 400 | BAD_REQUEST | リクエスト不正 |
| 400 | VALIDATION_ERROR | バリデーションエラー |
| 401 | UNAUTHORIZED | 認証エラー |
| 401 | TOKEN_EXPIRED | トークン期限切れ |
| 403 | FORBIDDEN | アクセス権限なし |
| 404 | NOT_FOUND | リソースが見つからない |
| 409 | CONFLICT | 重複エラー |
| 413 | FILE_TOO_LARGE | ファイルサイズ超過 |
| 415 | UNSUPPORTED_TYPE | サポートされていないファイル形式 |
| 429 | RATE_LIMIT | レート制限超過 |
| 500 | INTERNAL_ERROR | サーバーエラー |
| 503 | SERVICE_UNAVAILABLE | サービス利用不可 |

### 4.3 エラー例

**バリデーションエラー:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力内容に問題があります",
    "details": {
      "name": "名前は100文字以内で入力してください",
      "room.width": "幅は1〜2000の範囲で入力してください"
    }
  }
}
```

**認証エラー:**
```json
{
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "セッションの有効期限が切れました。再度ログインしてください。"
  }
}
```

---

## 5. レート制限

### 5.1 制限値

| エンドポイント | 制限 | 対象 |
|---------------|------|------|
| 認証系 | 10 req/min | IP |
| 一般API | 100 req/min | ユーザー |
| AI API | 20 req/min | ユーザー |
| 画像アップロード | 30 req/min | ユーザー |

### 5.2 レスポンスヘッダー

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705312260
```

### 5.3 制限超過時

**Response: 429 Too Many Requests**
```json
{
  "error": {
    "code": "RATE_LIMIT",
    "message": "リクエスト制限を超えました。しばらくお待ちください。",
    "details": {
      "retry_after": 30
    }
  }
}
```

---

## 6. Webhook（Phase 3）

### 6.1 イベント一覧

| イベント | 説明 |
|---------|------|
| project.created | プロジェクト作成時 |
| project.updated | プロジェクト更新時 |
| project.deleted | プロジェクト削除時 |
| project.shared | プロジェクト共有時 |
| user.signup | ユーザー登録時 |

### 6.2 ペイロード

```json
{
  "event": "project.created",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "project_id": "uuid",
    "user_id": "uuid",
    "name": "新しいプロジェクト"
  }
}
```

---

## 7. SDK（クライアントライブラリ）

### 7.1 JavaScript SDK

```javascript
// インストール
// npm install @room-designer/sdk

import { RoomDesignerClient } from '@room-designer/sdk';

const client = new RoomDesignerClient({
  apiKey: 'your-api-key',
  baseUrl: 'https://api.room-designer.ai/v1'
});

// プロジェクト操作
const projects = await client.projects.list({ limit: 20 });
const project = await client.projects.get('uuid');
const newProject = await client.projects.create({ name: 'My Project' });
await client.projects.update('uuid', { name: 'Updated Name' });
await client.projects.delete('uuid');

// AI機能
const suggestions = await client.ai.suggest({
  room: { width: 400, height: 300 },
  styles: ['scandinavian'],
  furniture: [{ furniture_id: 'sofa_001' }]
});

// 画像アップロード
const image = await client.projects.uploadImage('uuid', file, 'room_photo');
```

---

## 8. 変更履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2025-01-15 | 初版作成 |

---

**ドキュメント終了**
