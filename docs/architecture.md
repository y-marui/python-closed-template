---
description: Template placeholder for the module and component structure of an application created from this closed Python template: layer dependency direction and a module table to fill in. Read it before implementing features that touch module boundaries.
read_when: implementing a feature, or checking module and component structure
---

# Architecture

モジュール・コンポーネント間の依存関係とエントリーポイントを記述する。

## Layer Dependency Direction

```
API → Service → Repository → Storage
```

逆依存・循環依存は禁止。

## Module Structure

| モジュール | 役割 | エントリーポイント |
|---|---|---|
| `core/` | ビジネスロジック | （ここに記述） |
| `api/` | HTTP インターフェース | （ここに記述） |
| `repository/` | データアクセス | （ここに記述） |

---

*このファイルはプロジェクト固有の内容に合わせて更新する。*
