---
description: File-level dependency map for the application created from this closed Python template: a source tree sketch and a dependency table to fill in after the first code exploration. Read it to find what depends on a file, and update it when exploration shows it is missing or stale.
read_when: locating which files import or call a module, or after exploring the code
---

# File Map

ファイルレベルの依存関係マップ。初回探索後に追記していく運用。

## src/

```
src/
├── core/           # ビジネスロジック（他モジュールに依存しない）
├── api/            # HTTP インターフェース（core に依存）
└── repository/     # データアクセス（core に依存）
```

## docs/

| ファイル | 内容 |
|---|---|
| `docs/private-package-pat.md` | private 依存の PAT 注入手順（正本）。英語参照版は `docs/private-package-pat-en.md`。README・README-jp から参照される |

## Dependencies

| ファイル | 依存先 | 備考 |
|---|---|---|
| （初回探索後に追記） | | |

---

*このファイルはプロジェクト固有の内容に合わせて随時更新する。*
