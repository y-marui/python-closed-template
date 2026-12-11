---
description: このクローズド Python アプリケーションテンプレートで AI が作業するときのタスク別の手順（バグ修正・機能実装・テスト作成）、レビューチェックリスト、pre-commit の自動チェック、CI パイプラインの構成。
read_when: コード変更・バグ修正・テスト作成・レビューの前、または pre-commit や CI の構成を確認するとき。
---

# Development Rules

`AI_CONTEXT.md` から分離した、作業の進め方に関する規則。タスク開始時に読む。

## Task Templates

### Bug Fix

1. 再現確認
2. エラーログ・スタックトレースを全文確認してから原因分析
3. 原因特定（推測で修正しない。必要なら既存コードを確認）
4. 修正方針を説明してから実装
5. 最小修正
6. テスト追加

### Feature Implementation

1. `docs/specification.md` 確認
2. `docs/architecture.md` 確認
3. 最小変更で実装
4. テスト追加

### Writing Tests

1. テスト対象の仕様を `docs/specification.md` で確認
2. 正常系・異常系・境界値を洗い出す
3. fixture は `tests/conftest.py` に定義
4. モックは Protocol ベースで注入する
5. テスト名は `test_<対象>_<条件>_<期待結果>` の形式

## Review Checklist

- 仕様準拠
- テスト存在
- 可読性
- 依存関係問題なし

## Security Hooks (pre-commit)

セットアップ手順は `docs/dev-charter/SECURITY_POLICY.md` の「Setup Steps」を参照。

以下が自動チェックされる：

| チェック | ツール |
|---|---|
| シークレット漏洩検知 | gitleaks |
| SSH 秘密鍵検知 | detect-private-key |
| `.env` ファイルのコミットブロック | detect-dotenv（local hook） |
| ローカル絶対パスのハードコード禁止 | no-hardcoded-local-paths |
| 500KB 超えファイルブロック | check-added-large-files |
| YAML/JSON 構文チェック | check-yaml / check-json |
| Shell スクリプト検証 | shellcheck |
| Markdown セクションヘッダの言語検証 | check-markdown-heading-language |

## CI Pipeline

```
security（pre-commit） / lint（ruff check / ruff format --check / mypy） / test（pytest）
  → build（インストール可能性確認） → gate（Required Checks）
```

docs-only の変更では `lint`/`test`/`build` は自動スキップされる（`changes` job が判定）。
`gate`（`Required Checks`）が Branch Protection の必須ステータスチェック。全て通過しないと PR はマージ不可。
