# 貸出管理システム API 仕様書

## ベースURL
```
http://localhost:8787
```

## 1. ユーザー関連 API

### ユーザー一覧取得
- **Method:** GET
- **URL:** `/api/users`
- **Description:** 全ユーザーの一覧を取得
- **Response Example:**
```json
[
  {
    "discord_id": "123456789",
    "name": "田中太郎"
  }
]
```

## 2. カテゴリ関連 API

### カテゴリ一覧取得
- **Method:** GET
- **URL:** `/api/categories`
- **Description:** 全カテゴリの一覧を取得
- **Response Example:**
```json
[
  {
    "category_id": 1,
    "category_name": "PC周辺機器"
  },
  {
    "category_id": 2,
    "category_name": "測定機器"
  }
]
```

### カテゴリ別備品一覧取得
- **Method:** GET
- **URL:** `/api/categories/{id}/objects`
- **Description:** 指定されたカテゴリの備品一覧を取得
- **Path Parameters:**
  - `id`: カテゴリID (例: 1)
- **Response Example:**
```json
[
  {
    "object_id": 1,
    "code_value": "PC001",
    "object_name": "ノートパソコン",
    "category_id": 1,
    "category_name": "PC周辺機器"
  }
]
```

## 3. 備品関連 API

### 備品一覧取得
- **Method:** GET
- **URL:** `/api/objects`
- **Description:** 全備品の一覧を取得
- **Response Example:**
```json
[
  {
    "object_id": 1,
    "code_value": "PC001",
    "object_name": "ノートパソコン",
    "category_id": 1,
    "category_name": "PC周辺機器"
  }
]
```

### 備品作成
- **Method:** POST
- **URL:** `/api/objects`
- **Description:** 新しい備品を作成
- **Headers:**
  - `Content-Type: application/json`
- **Request Body:**
```json
{
  "code_value": "PC002",
  "object_name": "デスクトップPC",
  "category_id": 1
}
```
- **Response Example (201):**
```json
{
  "message": "Object created successfully",
  "id": 2,
  "object": {
    "object_id": 2,
    "code_value": "PC002",
    "object_name": "デスクトップPC",
    "category_id": 1
  }
}
```

### バーコードで備品検索
- **Method:** GET
- **URL:** `/api/objects/by-code/{code}`
- **Description:** バーコードで備品を検索し、貸出状況も含めて取得
- **Path Parameters:**
  - `code`: バーコード値 (例: PC001)
- **Response Example:**
```json
{
  "object_id": 1,
  "code_value": "PC001",
  "object_name": "ノートパソコン",
  "category_id": 1,
  "category_name": "PC周辺機器",
  "is_lent": true,
  "lent_id": "LENT001",
  "lent_date": "2025-01-15T10:30:00.000Z",
  "lent_to_user": "田中太郎"
}
```

## 4. 貸出記録関連 API

### 貸出記録一覧取得
- **Method:** GET
- **URL:** `/api/lent-records`
- **Description:** 貸出記録の一覧を取得
- **Query Parameters (Optional):**
  - `status`: `active` (貸出中のみ) | `returned` (返却済みのみ)
- **Examples:**
  - 全記録: `/api/lent-records`
  - 貸出中のみ: `/api/lent-records?status=active`
  - 返却済みのみ: `/api/lent-records?status=returned`
- **Response Example:**
```json
[
  {
    "id": 1,
    "lent_id": "LENT001",
    "object_id": 1,
    "discord_id": "123456789",
    "lent_date": "2025-01-15T10:30:00.000Z",
    "lent_state": true,
    "user_name": "田中太郎",
    "object_name": "ノートパソコン",
    "code_value": "PC001",
    "category_name": "PC周辺機器"
  }
]
```

### 貸出処理
- **Method:** POST
- **URL:** `/api/lent-records`
- **Description:** 備品を貸し出し
- **Headers:**
  - `Content-Type: application/json`
- **Request Body:**
```json
{
  "lent_id": "LENT002",
  "object_id": 1,
  "discord_id": "123456789"
}
```
- **Response Example (201):**
```json
{
  "message": "Item lent successfully",
  "id": 2,
  "lent_record": {
    "id": 2,
    "lent_id": "LENT002",
    "object_id": 1,
    "discord_id": "123456789",
    "lent_state": true
  }
}
```

### 返却処理
- **Method:** PUT
- **URL:** `/api/lent-records/{id}/return`
- **Description:** 貸出中の備品を返却
- **Path Parameters:**
  - `id`: 貸出記録ID (例: 1)
- **Response Example (200):**
```json
{
  "message": "Item returned successfully"
}
```

## エラーレスポンス

### よくあるエラー

#### 400 Bad Request
```json
{
  "error": "lent_id, object_id, and discord_id are required"
}
```

#### 404 Not Found
```json
{
  "error": "Object not found"
}
```

#### 409 Conflict
```json
{
  "error": "Object with this code already exists"
}
```

#### 500 Internal Server Error
```json
{
  "error": "Failed to fetch objects"
}
```

## Postman設定例

### Environment Variables
```
base_url: http://localhost:8787
```

### Headers (共通)
```
Content-Type: application/json
```

### テストデータサンプル

#### ユーザー作成用データ (手動でDBに挿入)
```sql
INSERT INTO users (discord_id, name) VALUES ('123456789', '田中太郎');
INSERT INTO categories (category_name) VALUES ('PC周辺機器');
```

#### 備品作成用JSON
```json
{
  "code_value": "TEST001",
  "object_name": "テスト機器",
  "category_id": 1
}
```

#### 貸出用JSON
```json
{
  "lent_id": "LENT_TEST_001",
  "object_id": 1,
  "discord_id": "123456789"
}
```