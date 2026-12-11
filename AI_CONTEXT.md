---
description: AI ツール向けの共通コンテキスト。このクローズド Python アプリケーションテンプレートで、参照順序・プロジェクト概要・コーディング規則・憲章の適用・AI の振る舞い・禁止事項を定める。セッション開始時に読む。
read_when: セッション開始時、およびプロジェクト固有のルールを確認・追記するとき。
---

# AI_CONTEXT.md

このファイルは Claude Code・GitHub Copilot など AI ツールがセッション開始時に参照する唯一のコンテキストファイルです。

## Document Reference Order

AI はセッション開始時に以下の順序でドキュメントを参照する：

1. **AI_CONTEXT.md**（本ファイル：AI固有の指示・guardrails）
2. **README.md**（概要・セットアップ）
3. **docs/architecture.md**（モジュール・コンポーネント構造）— 詳細が必要な場合のみ
4. **docs/file-map.md**（ファイルレベルの依存関係）— 詳細が必要な場合のみ
5. **docs/specification.md**（機能仕様・データフロー）— 詳細が必要な場合のみ
6. **docs/development-rules.md**（タスク別の手順・レビュー観点・pre-commit・CI）— コード変更・テスト作成・レビューの前に読む
7. **docs/private-package-pat.md**（private 依存の PAT 注入手順）— private 依存・CI の認証を扱うときのみ

---

## Project Overview

**目的**: AI支援開発用のクローズド Python アプリケーションテンプレート。
uv + Claude Code + GitHub Copilot 前提の開発体制。

**チーム規模**: 1〜3名の小規模チームで開発。将来的に外部メンテナンスへの移行を想定。

**言語ポリシー**: クローズドプロジェクトのため、ドキュメント・コメントは**日本語**を正本とする。

### Tech Stack

バージョン管理・パッケージ管理・Lint/Format・型チェックの一般方針は
[docs/dev-charter/topics/python/PYTHON_DEV_ENV.md](docs/dev-charter/topics/python/PYTHON_DEV_ENV.md)
を参照（CLI を実装する場合は
[docs/dev-charter/topics/python/PYTHON_CLI.md](docs/dev-charter/topics/python/PYTHON_CLI.md) も参照）。
CI（GitHub Actions）は push / PR のたびに実行する。

### Main Directories

```
.
├── src/              # ソースコード（core / api / repository）
├── docs/
│   ├── architecture.md
│   ├── development-rules.md
│   ├── specification.md
│   ├── file-map.md
│   ├── ui-design.md
│   ├── private-package-pat.md
│   └── dev-charter/  # 開発憲章（参照元）
└── .github/
    └── workflows/ci.yml
```

### Module Structure

| モジュール | 役割 |
|---|---|
| `core` | ビジネスロジック |
| `api` | HTTP インターフェース |
| `repository` | データアクセス |

### Architecture (Layer Dependency Direction)

```
API → Service → Repository → Storage
```

逆依存・循環依存は禁止。

---

## Coding Rules

- 可読性優先
- 関数は50行以内
- 単一責務
- 循環依存禁止
- コメントは「なぜそうするか」のみ書く（コードから自明な処理には書かない）

---

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は `docs/` 内のファイルに限らず、`AI_CONTEXT.md`・`README.md` 等のルートファイルも含む。

---

## Applied Charter Principles

> 開発フロー・コードスタイル・命名規則・コードレビューチェックリストは [CONTRIBUTING.md](CONTRIBUTING.md) を参照。

### AI Behavior Principles

- **Scope（スコープ厳守）**: 会話の主題・タスク・ゴールを AI が勝手に変更しない。話題変更はユーザーが明示するか、AI の提案をユーザーが許可した場合のみ
- **Uncertainty（不明点の扱い）**: 重要な情報不足や曖昧さは質問する。軽微な不足は合理的な仮定で補い、仮定を明示する。推測で断定しない。不明点は以下の順で対応する：
  1. 推測しない
  2. TODO を書く
  3. Issue 提案
- 不明点・未定項目は**作業前に1回でまとめて**質問する（推測で進めない）
  - **確認必須**: ゴール（完了条件）・言語/FW/バージョン制約・新規 or 既存コード修正・テストの要否・影響範囲
  - **確認不要（既存コードに合わせる）**: コードスタイル・ファイル配置・軽微な実装詳細
- 大きな変更前に方針を説明してから着手する
- **不要な依存追加禁止**: 既存の依存で解決できないか先に検討する
- エラー発生時は「原因分析 → 修正方針説明 → 実装」の順で進める（エラーログ・スタックトレースは必ず全文確認）
- スコープを勝手に変更しない（話題変更はユーザーが明示した場合のみ）

---

## Project-Specific Rules

### AI Context Priority

1. **タスクコンテキスト**（Issue / Pull Request の内容）
2. **プロジェクトコンテキスト**（本ファイル・以下の読み込みファイル群）
3. **開発憲章**（`docs/dev-charter/`）
4. **グローバルコンテキスト**

### How to Reference the Charter

不明点が憲章（`docs/dev-charter/`）に関係する場合は全ファイルを検索せず、以下の手順で参照する：

次の変更を始める前に、該当トピックを確認する: UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用。

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（1〜2件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

### Hooks and CI

pre-commit の自動チェックと CI パイプラインは [docs/development-rules.md](docs/development-rules.md) を参照。

### Monetization

現時点でマネタイズ計画なし。計画が生じた場合は `MONETIZATION.md` を作成し、本ファイルに概要を追記すること。

### Document Permissions

- `docs/` は人間・AI 共用の仕様書。AI も更新できるが、仕様・設計判断の変更はユーザーの依頼または提案への承認を経て記述する
- `docs/dev-charter/` 配下のファイルは **直接編集しない**。変更が必要な場合は dev-charter リポジトリ本体に Issue を立て、`git subtree pull` でアップデートを取り込む

---

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：
  - GitHub Copilot：バグ修正・細かな実装・コーディング補助・単体テスト作成（標準担当より実装寄りの役割）
  - Claude Code 作業中は Copilot 提案を参考程度に（盲目的に受け入れない）

### GitHub Operations

Issue を作成する場合は、必ずリポジトリオーナーを `assignee` に設定する。

```bash
gh issue create --title "..." --body "..." --assignee @me
```

> `@me` はトークンのオーナーに解決されるため、ユーザー名のハードコードは不要。

---

## Prohibited Actions

### Security Constraints

- シークレット・APIキー・パスワード・トークンをコードにハードコードしない
- `.env` ファイルをコミットしない（`.env.example` のみ許可）
- ローカル絶対パス（`/Users/...` / `/home/...`）をコードにハードコードしない
- **シークレットを含むファイルやコードを AI に渡さない**（プロンプト・コンテキストファイル含む）
- AI が生成したコードは必ずレビューしてからコミットする

### Out-of-Scope Changes Are Prohibited

- **API レスポンス変更・エンドポイント削除**（破壊的変更禁止）
- **ディレクトリ変更・モジュール移動**（アーキテクチャ一貫性のため）
- **依存追加**（ライセンス・セキュリティリスクのため。必要な場合は Issue を作成してレビューを受ける）
- 大規模リファクタ（意図しない挙動変化防止のため）
- AI との会話ログをリポジトリにコミットしない
