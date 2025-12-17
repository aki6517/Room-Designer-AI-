# Room Designer AI データベース設計書

## 1. 概要

本ドキュメントは、Room Designer AI のデータ永続化に関する設計を定義します。

### 1.1 Phase別データストア

| Phase | データストア | 用途 |
|-------|-------------|------|
| MVP | LocalStorage + IndexedDB | クライアントサイドのみ |
| Phase 2+ | Supabase (PostgreSQL) | サーバーサイドデータ管理 |

---

## 2. LocalStorage 設計（MVP Phase）

### 2.1 データ構造概要

```
LocalStorage (5MB上限)
├── rd_projects_meta    # プロジェクトメタデータ一覧
├── rd_app_settings     # アプリ設定
├── rd_user_prefs       # ユーザー設定
└── rd_analytics_queue  # 未送信アナリティクスデータ

IndexedDB (容量制限なし ※ブラウザ依存)
└── RoomDesignerDB
    ├── projects        # プロジェクト詳細データ
    ├── images          # 画像データ（Base64）
    └── furniture_cache # 家具画像キャッシュ
```

### 2.2 LocalStorage キー定義

#### rd_projects_meta（プロジェクト一覧）

```javascript
{
  version: "1.0",
  lastUpdated: "2025-01-15T10:30:00Z",
  projects: [
    {
      id: "proj_abc123",
      name: "リビング改装案",
      thumbnailKey: "thumb_abc123",
      styles: ["scandinavian", "modern"],
      furnitureCount: 8,
      createdAt: "2025-01-15T10:30:00Z",
      updatedAt: "2025-01-15T12:45:00Z"
    }
  ]
}
```

#### rd_app_settings（アプリ設定）

```javascript
{
  version: "1.0",
  theme: "light",
  language: "ja",
  gridSize: 40,
  showGrid: true,
  showRuler: true,
  autoSave: true,
  autoSaveInterval: 30000,
  tutorialCompleted: false
}
```

### 2.3 IndexedDB スキーマ

```javascript
const dbSchema = {
  projects: {
    keyPath: "id",
    indexes: [
      { name: "updatedAt", keyPath: "updatedAt", unique: false }
    ]
  },
  images: {
    keyPath: "id",
    indexes: [
      { name: "projectId", keyPath: "projectId", unique: false },
      { name: "type", keyPath: "type", unique: false }
    ]
  },
  furnitureCache: {
    keyPath: "id",
    indexes: [
      { name: "category", keyPath: "category", unique: false }
    ]
  }
};
```

### 2.4 IndexedDB データ構造

#### projects ストア

```javascript
{
  id: "proj_abc123",
  version: "1.0",
  name: "リビング改装案",
  
  room: {
    photoId: "img_room_abc123",
    width: 400,
    height: 300,
    shape: "rectangle"
  },
  
  styles: ["scandinavian", "modern"],
  
  furniture: [
    {
      id: "f_001",
      type: "sofa",
      variant: "3-seater",
      position: { x: 120, y: 200 },
      rotation: 0,
      size: { width: 200, height: 90 },
      color: "#808080",
      zIndex: 1,
      locked: false,
      visible: true
    }
  ],
  
  canvas: {
    gridSize: 40,
    showGrid: true,
    showRuler: true,
    zoom: 1.0,
    panOffset: { x: 0, y: 0 },
    backgroundColor: "#FFFFFF"
  },
  
  history: {
    past: [],
    future: []
  },
  
  createdAt: "2025-01-15T10:30:00Z",
  updatedAt: "2025-01-15T12:45:00Z"
}
```

#### images ストア

```javascript
{
  id: "img_room_abc123",
  projectId: "proj_abc123",
  type: "room_photo",
  data: "data:image/jpeg;base64,...",
  originalFileName: "living_room.jpg",
  mimeType: "image/jpeg",
  width: 1920,
  height: 1080,
  size: 1048576,
  createdAt: "2025-01-15T10:30:00Z"
}
```

---

## 3. PostgreSQL 設計（Phase 2+）

### 3.1 ER図

```mermaid
erDiagram
    users ||--o{ projects : "owns"
    users ||--o{ likes : "gives"
    projects ||--o{ furniture_placements : "contains"
    projects ||--o{ likes : "receives"
    projects ||--o{ project_images : "has"
    projects ||--o{ project_styles : "has"

    users {
        uuid id PK
        varchar email UK
        varchar display_name
        varchar avatar_url
        varchar plan
        jsonb preferences
        timestamp created_at
        timestamp updated_at
    }

    projects {
        uuid id PK
        uuid user_id FK
        varchar name
        integer room_width
        integer room_height
        varchar room_shape
        boolean is_public
        varchar share_token UK
        integer likes_count
        integer views_count
        jsonb canvas_settings
        timestamp created_at
        timestamp updated_at
    }

    project_styles {
        uuid id PK
        uuid project_id FK
        varchar style_id
        integer priority
    }

    furniture_placements {
        uuid id PK
        uuid project_id FK
        varchar furniture_id
        varchar variant
        integer position_x
        integer position_y
        integer rotation
        integer width
        integer height
        varchar color
        integer z_index
        boolean locked
        boolean visible
        timestamp created_at
    }

    furniture_master {
        varchar id PK
        varchar category
        varchar type
        varchar name_ja
        varchar name_en
        jsonb default_size
        jsonb variants
        text[] colors
        text[] styles
        varchar icon_url
        boolean is_active
    }

    style_master {
        varchar id PK
        varchar name_ja
        varchar name_en
        text description_ja
        text[] colors
        text[] keywords
        varchar thumbnail_url
        integer display_order
        boolean is_active
    }

    project_images {
        uuid id PK
        uuid project_id FK
        varchar type
        varchar storage_path
        varchar original_filename
        varchar mime_type
        integer width
        integer height
        integer size_bytes
        timestamp created_at
    }

    likes {
        uuid id PK
        uuid user_id FK
        uuid project_id FK
        timestamp created_at
    }
```

### 3.2 テーブル定義

#### users テーブル

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(100),
    avatar_url VARCHAR(500),
    plan VARCHAR(20) DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'business')),
    preferences JSONB DEFAULT '{
        "theme": "light",
        "language": "ja",
        "emailNotifications": true
    }'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_plan ON users(plan);
```

#### projects テーブル

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(200) NOT NULL,
    room_width INTEGER CHECK (room_width > 0 AND room_width <= 2000),
    room_height INTEGER CHECK (room_height > 0 AND room_height <= 2000),
    room_shape VARCHAR(20) DEFAULT 'rectangle' CHECK (room_shape IN ('rectangle', 'L-shape', 'custom')),
    is_public BOOLEAN DEFAULT false,
    share_token VARCHAR(50) UNIQUE,
    likes_count INTEGER DEFAULT 0 CHECK (likes_count >= 0),
    views_count INTEGER DEFAULT 0 CHECK (views_count >= 0),
    canvas_settings JSONB DEFAULT '{
        "gridSize": 40,
        "showGrid": true,
        "showRuler": true,
        "zoom": 1.0,
        "panOffset": {"x": 0, "y": 0}
    }'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TRIGGER update_projects_updated_at
    BEFORE UPDATE ON projects
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE INDEX idx_projects_user_id ON projects(user_id);
CREATE INDEX idx_projects_is_public ON projects(is_public) WHERE is_public = true;
CREATE INDEX idx_projects_share_token ON projects(share_token) WHERE share_token IS NOT NULL;
CREATE INDEX idx_projects_created_at ON projects(created_at DESC);
CREATE INDEX idx_projects_likes_count ON projects(likes_count DESC) WHERE is_public = true;
```

#### project_styles テーブル

```sql
CREATE TABLE project_styles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    style_id VARCHAR(50) NOT NULL,
    priority INTEGER DEFAULT 1 CHECK (priority >= 1 AND priority <= 2),
    UNIQUE(project_id, style_id)
);

CREATE INDEX idx_project_styles_project ON project_styles(project_id);
```

#### furniture_placements テーブル

```sql
CREATE TABLE furniture_placements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    furniture_id VARCHAR(50) NOT NULL,
    variant VARCHAR(50),
    position_x INTEGER NOT NULL CHECK (position_x >= 0),
    position_y INTEGER NOT NULL CHECK (position_y >= 0),
    rotation INTEGER DEFAULT 0 CHECK (rotation >= 0 AND rotation < 360),
    width INTEGER NOT NULL CHECK (width > 0),
    height INTEGER NOT NULL CHECK (height > 0),
    color VARCHAR(20),
    z_index INTEGER DEFAULT 0,
    locked BOOLEAN DEFAULT false,
    visible BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_furniture_placements_project ON furniture_placements(project_id);
```

#### furniture_master テーブル

```sql
CREATE TABLE furniture_master (
    id VARCHAR(50) PRIMARY KEY,
    category VARCHAR(50) NOT NULL CHECK (category IN ('living', 'dining', 'bedroom', 'office', 'outdoor', 'common')),
    type VARCHAR(50) NOT NULL,
    name_ja VARCHAR(100) NOT NULL,
    name_en VARCHAR(100) NOT NULL,
    default_size JSONB NOT NULL DEFAULT '{"width": 100, "height": 100}'::jsonb,
    variants JSONB DEFAULT '[]'::jsonb,
    colors TEXT[] DEFAULT ARRAY['#808080'],
    styles TEXT[] DEFAULT ARRAY[]::TEXT[],
    icon_url VARCHAR(500),
    thumbnail_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_furniture_master_category ON furniture_master(category);
CREATE INDEX idx_furniture_master_active ON furniture_master(is_active) WHERE is_active = true;
```

#### style_master テーブル

```sql
CREATE TABLE style_master (
    id VARCHAR(50) PRIMARY KEY,
    name_ja VARCHAR(50) NOT NULL,
    name_en VARCHAR(50) NOT NULL,
    description_ja TEXT,
    description_en TEXT,
    colors TEXT[] DEFAULT ARRAY[]::TEXT[],
    keywords TEXT[] DEFAULT ARRAY[]::TEXT[],
    thumbnail_url VARCHAR(500),
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_style_master_active ON style_master(is_active, display_order);
```

#### project_images テーブル

```sql
CREATE TABLE project_images (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    type VARCHAR(30) NOT NULL CHECK (type IN ('room_photo', 'thumbnail', 'export', 'ai_generated')),
    storage_path VARCHAR(500) NOT NULL,
    original_filename VARCHAR(255),
    mime_type VARCHAR(50) DEFAULT 'image/jpeg',
    width INTEGER,
    height INTEGER,
    size_bytes INTEGER,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_project_images_project ON project_images(project_id);
```

#### likes テーブル

```sql
CREATE TABLE likes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(user_id, project_id)
);

CREATE INDEX idx_likes_project ON likes(project_id);

CREATE OR REPLACE FUNCTION update_project_likes_count()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE projects SET likes_count = likes_count + 1 WHERE id = NEW.project_id;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE projects SET likes_count = likes_count - 1 WHERE id = OLD.project_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_likes_count
    AFTER INSERT OR DELETE ON likes
    FOR EACH ROW
    EXECUTE FUNCTION update_project_likes_count();
```

### 3.3 Row Level Security (RLS)

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE project_styles ENABLE ROW LEVEL SECURITY;
ALTER TABLE furniture_placements ENABLE ROW LEVEL SECURITY;
ALTER TABLE project_images ENABLE ROW LEVEL SECURITY;
ALTER TABLE likes ENABLE ROW LEVEL SECURITY;

-- users ポリシー
CREATE POLICY "Users can view own profile"
    ON users FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
    ON users FOR UPDATE USING (auth.uid() = id);

-- projects ポリシー
CREATE POLICY "Anyone can view public projects"
    ON projects FOR SELECT
    USING (is_public = true OR auth.uid() = user_id);

CREATE POLICY "Users can create own projects"
    ON projects FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own projects"
    ON projects FOR UPDATE USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own projects"
    ON projects FOR DELETE USING (auth.uid() = user_id);

-- likes ポリシー
CREATE POLICY "Anyone can view likes"
    ON likes FOR SELECT USING (true);

CREATE POLICY "Users can manage own likes"
    ON likes FOR ALL USING (auth.uid() = user_id);
```

### 3.4 初期データ投入

```sql
-- スタイルマスターデータ
INSERT INTO style_master (id, name_ja, name_en, description_ja, colors, keywords, display_order) VALUES
('scandinavian', '北欧', 'Scandinavian', 
 'シンプルで機能的、自然素材を活かした温かみのあるスタイル',
 ARRAY['#FFFFFF', '#F5F5DC', '#8B7355', '#A8B89F'],
 ARRAY['シンプル', 'ナチュラル', '木目', '白基調'], 1),
('modern', 'モダン', 'Modern',
 'シャープなラインと無駄のないデザインが特徴',
 ARRAY['#FFFFFF', '#000000', '#808080', '#C0C0C0'],
 ARRAY['シャープ', 'ミニマル', 'モノトーン'], 2),
('industrial', 'インダストリアル', 'Industrial',
 'レンガや金属など工業的な素材感を活かしたスタイル',
 ARRAY['#3A3A3A', '#8B4513', '#696969', '#B87333'],
 ARRAY['ヴィンテージ', 'メタル', 'レンガ'], 3),
('japanese_modern', '和モダン', 'Japanese Modern',
 '日本の伝統美と現代的なデザインを融合',
 ARRAY['#F5F5DC', '#8B7355', '#3A3A3A', '#A8B89F'],
 ARRAY['和風', '畳', '木目', '落ち着き'], 4),
('bohemian', 'ボヘミアン', 'Bohemian',
 '自由で個性的、カラフルな色使いが特徴',
 ARRAY['#E8725D', '#F4E4D7', '#A8B89F', '#FFD700'],
 ARRAY['エスニック', 'カラフル', '自由'], 5),
('luxury', 'ラグジュアリー', 'Luxury',
 '高級感のある素材と上品な色使いで演出',
 ARRAY['#FFD700', '#000000', '#FFFFFF', '#8B008B'],
 ARRAY['高級', 'エレガント', 'ゴールド'], 6);

-- 家具マスターデータ
INSERT INTO furniture_master (id, category, type, name_ja, name_en, default_size, variants, colors, styles) VALUES
('sofa_001', 'living', 'sofa', '3人掛けソファ', '3-Seater Sofa',
 '{"width": 200, "height": 90}'::jsonb,
 '[{"id": "2-seater", "name_ja": "2人掛け", "size": {"width": 140, "height": 80}}]'::jsonb,
 ARRAY['#808080', '#3A3A3A', '#F5F5DC', '#8B7355'],
 ARRAY['scandinavian', 'modern', 'industrial']),
('table_001', 'living', 'table', 'コーヒーテーブル', 'Coffee Table',
 '{"width": 100, "height": 60}'::jsonb,
 '[{"id": "round", "name_ja": "円形", "size": {"width": 80, "height": 80}}]'::jsonb,
 ARRAY['#8B7355', '#3A3A3A', '#FFFFFF'],
 ARRAY['scandinavian', 'modern', 'japanese_modern']),
('bed_001', 'bedroom', 'bed', 'ダブルベッド', 'Double Bed',
 '{"width": 140, "height": 200}'::jsonb,
 '[{"id": "single", "name_ja": "シングル", "size": {"width": 100, "height": 200}}]'::jsonb,
 ARRAY['#F5F5DC', '#808080', '#3A3A3A'],
 ARRAY['scandinavian', 'modern', 'luxury']),
('plant_001', 'common', 'plant', '観葉植物（中）', 'Indoor Plant',
 '{"width": 40, "height": 40}'::jsonb,
 '[{"id": "small", "name_ja": "小", "size": {"width": 25, "height": 25}}]'::jsonb,
 ARRAY['#228B22'],
 ARRAY['scandinavian', 'bohemian', 'japanese_modern']);
```

---

## 4. データマイグレーション

### 4.1 LocalStorage → Supabase 移行

```javascript
async function migrateToSupabase(supabase, userId) {
  const meta = JSON.parse(localStorage.getItem('rd_projects_meta') || '{}');
  
  if (!meta.projects?.length) return { success: true, migrated: 0 };
  
  let migrated = 0;
  
  for (const projectMeta of meta.projects) {
    const project = await getProjectFromIndexedDB(projectMeta.id);
    if (!project) continue;
    
    // プロジェクト保存
    const { data: newProject } = await supabase
      .from('projects')
      .insert({
        user_id: userId,
        name: project.name,
        room_width: project.room?.width,
        room_height: project.room?.height,
        canvas_settings: project.canvas
      })
      .select()
      .single();
    
    // スタイル保存
    if (project.styles?.length) {
      await supabase.from('project_styles').insert(
        project.styles.map((s, i) => ({
          project_id: newProject.id,
          style_id: s,
          priority: i + 1
        }))
      );
    }
    
    // 家具保存
    if (project.furniture?.length) {
      await supabase.from('furniture_placements').insert(
        project.furniture.map(f => ({
          project_id: newProject.id,
          furniture_id: f.type,
          variant: f.variant,
          position_x: f.position.x,
          position_y: f.position.y,
          rotation: f.rotation,
          width: f.size.width,
          height: f.size.height,
          color: f.color,
          z_index: f.zIndex
        }))
      );
    }
    
    migrated++;
  }
  
  return { success: true, migrated };
}
```

---

## 5. クエリ最適化

### 5.1 よく使うクエリ

```sql
-- プロジェクト一覧（サマリー）
CREATE VIEW project_summaries AS
SELECT 
    p.id, p.user_id, p.name, p.is_public,
    p.likes_count, p.views_count, p.created_at,
    u.display_name as author_name,
    COALESCE(
        (SELECT array_agg(ps.style_id ORDER BY ps.priority)
         FROM project_styles ps WHERE ps.project_id = p.id),
        ARRAY[]::VARCHAR[]
    ) as styles,
    (SELECT COUNT(*) FROM furniture_placements fp WHERE fp.project_id = p.id) as furniture_count
FROM projects p
JOIN users u ON p.user_id = u.id;
```

### 5.2 N+1問題回避

```javascript
// 関連データを一括取得
async function getProjectWithDetails(supabase, projectId) {
  return await supabase
    .from('projects')
    .select(`
      *,
      project_styles (style_id, priority),
      furniture_placements (*),
      project_images (id, type, storage_path),
      users (display_name, avatar_url)
    `)
    .eq('id', projectId)
    .single();
}
```

---

## 6. 変更履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2025-01-15 | 初版作成 |

---

**ドキュメント終了**
