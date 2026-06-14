# タスク管理API 仕様書

## 概要
- このAPIで何を扱うか: タスクの作成・取得・更新・削除を行う、学習用のタスク管理APIです。

## 共通仕様
- Base URL: `http://localhost:8080`
- Content-Type: `application/json`
- 日時形式: ISO 8601（例: `2026-06-13T09:00:00+09:00`）

## データ項目

| フィールド | 型 | 必須 | 説明 | 制約 |
|---|---|---|---|---|
| `id` | integer | — | サーバーが自動採番するタスクの識別子 | 1以上の整数 |
| `title` | string | ✓ | タスクのタイトル | 1〜255文字、空文字不可 |
| `description` | string \| null | 任意 | タスクの詳細説明 | 1000文字以内、省略時は `null` |
| `status` | string | 任意（省略時: `todo`） | 進捗状態 | `todo` / `doing` / `done` のみ |
| `due_date` | string \| null | 任意 | 期限日時 | ISO 8601形式、省略時は `null` |
| `created_at` | string | — | 作成日時（サーバーが自動設定） | ISO 8601形式 |
| `updated_at` | string | — | 最終更新日時（サーバーが自動更新） | ISO 8601形式 |

> `—` はリクエストで送る必要がない（サーバー側で管理する）項目です。

### status の状態遷移

```
todo（未着手）→ doing（進行中）→ done（完了）
```

> 逆方向への変更も可能です（例: `done` → `todo`）。

---

## 共通エラーレスポンス形式

エラーが発生した場合は、すべて以下の形式で返します。

```json
{
  "error": {
    "code": "エラーコード（大文字スネークケース）",
    "message": "人が読めるエラーの説明"
  }
}
```

### エラーコード一覧

| code | HTTPステータス | 発生条件 |
|---|---|---|
| `NOT_FOUND` | 404 | 指定したIDのタスクが存在しない |
| `BAD_REQUEST` | 400 | 必須項目の欠落など形式が不正 |
| `VALIDATION_ERROR` | 422 | statusの値が規定外など意味が不正 |
| `INTERNAL_SERVER_ERROR` | 500 | サーバー内部の想定外エラー |

---

## 1. ヘルスチェック
- Method: `GET`
- Path: `/health`

### Response 200
```json
{
  "status": "ok"
}
```

---

## 2. 一覧取得
- Method: `GET`
- Path: `/tasks`

### Response 200
```json
{
  "items": [
    {
      "id": 1,
      "title": "Pythonの復習をする",
      "description": "Week1の内容を見直す",
      "status": "todo",
      "due_date": "2026-06-20T18:00:00+09:00",
      "created_at": "2026-06-13T09:00:00+09:00",
      "updated_at": "2026-06-13T09:00:00+09:00"
    },
    {
      "id": 2,
      "title": "FastAPIのドキュメントを読む",
      "description": null,
      "status": "doing",
      "due_date": null,
      "created_at": "2026-06-13T10:00:00+09:00",
      "updated_at": "2026-06-13T11:00:00+09:00"
    }
  ],
  "total": 2
}
```

> タスクが0件の場合は `items: []`、`total: 0` を返します（404ではありません）。

---

## 3. 1件取得
- Method: `GET`
- Path: `/tasks/{task_id}`

### Response 200
```json
{
  "id": 1,
  "title": "Pythonの復習をする",
  "description": "Week1の内容を見直す",
  "status": "todo",
  "due_date": "2026-06-20T18:00:00+09:00",
  "created_at": "2026-06-13T09:00:00+09:00",
  "updated_at": "2026-06-13T09:00:00+09:00"
}
```

### Response 404
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "task not found"
  }
}
```

---

## 4. 新規作成
- Method: `POST`
- Path: `/tasks`

### Request
```json
{
  "title": "FastAPIを試す",
  "description": "POST /tasks を実装する",
  "status": "todo",
  "due_date": "2026-06-27T20:00:00+09:00"
}
```

| フィールド | 必須 | 型 | 補足 |
|---|---|---|---|
| `title` | ✓ | string | 空文字は不可、255文字以内 |
| `description` | 任意 | string \| null | 省略時は `null`、1000文字以内 |
| `status` | 任意 | string | 省略時は `todo` |
| `due_date` | 任意 | string \| null | ISO 8601形式、省略時は `null` |

### Response 201
```json
{
  "id": 3,
  "title": "FastAPIを試す",
  "description": "POST /tasks を実装する",
  "status": "todo",
  "due_date": "2026-06-27T20:00:00+09:00",
  "created_at": "2026-06-13T12:00:00+09:00",
  "updated_at": "2026-06-13T12:00:00+09:00"
}
```

### Response 400
```json
{
  "error": {
    "code": "BAD_REQUEST",
    "message": "title is required"
  }
}
```

### Response 422
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "status must be one of: todo, doing, done"
  }
}
```

---

## 5. 更新
- Method: `PUT`
- Path: `/tasks/{task_id}`

### Request
```json
{
  "title": "FastAPIを試す",
  "description": "PUT /tasks/{task_id} も実装する",
  "status": "done",
  "due_date": "2026-06-28T20:00:00+09:00"
}
```

| フィールド | 必須 | 型 | 補足 |
|---|---|---|---|
| `title` | ✓ | string | 空文字は不可、255文字以内 |
| `description` | ✓ | string \| null | 消したい場合は `null` を明示的に送る |
| `status` | ✓ | string | `todo` / `doing` / `done` のいずれか |
| `due_date` | ✓ | string \| null | 消したい場合は `null` を明示的に送る |

### Response 200
```json
{
  "id": 3,
  "title": "FastAPIを試す",
  "description": "PUT /tasks/{task_id} も実装する",
  "status": "done",
  "due_date": "2026-06-28T20:00:00+09:00",
  "created_at": "2026-06-13T12:00:00+09:00",
  "updated_at": "2026-06-13T13:30:00+09:00"
}
```

### Response 404
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "task not found"
  }
}
```

### Response 422
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "status must be one of: todo, doing, done"
  }
}
```

---

## 6. 削除
- Method: `DELETE`
- Path: `/tasks/{task_id}`

### Response 204
- 本文なし

### Response 404
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "task not found"
  }
}
```



