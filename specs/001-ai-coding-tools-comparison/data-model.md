# Phase 1 Data Model: AIコーディングツール 技術調査・比較サイト

**Feature**: `001-ai-coding-tools-comparison` | **Date**: 2026-05-30

spec.md の Key Entities を実装可能な構造に落とし込む。永続化はリポジトリ内JSON（`data/*.json`）。下記の型は `frontend/types/tool.ts` と `contracts/tools.schema.json` の基準とする。

---

## エンティティ一覧と関係

```text
Criterion (評価軸) 1 ──< Rating (評価) >── 1 Tool (ツール)
Tool (ツール)      1 ──< Rating
Rating             1 ──> Source (出典)   ※0..n
Tool               1 ──< Source          ※詳細項目ごとの出典
Recommendation (おすすめ) >── 1 Tool（推奨ツール参照）
```

- ひとつの **Tool** は複数の **Criterion** について **Rating** を持つ（マトリクス＝星取表）。
- **Rating** と Tool の詳細項目は **Source**（出典）を 0..n 持ち、各 Source は取得日を持つ。
- **Recommendation** は利用シナリオに対し1つ以上の Tool を推奨理由付きで参照する。

---

## Tool（ツール）

比較対象のAIコーディングツール。

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `slug` | string | ✓ | URL用の一意識別子（例: `claude-code`） |
| `name` | string | ✓ | 表示名（例: Claude Code） |
| `vendor` | string | ✓ | 提供元 |
| `summary` | string | ✓ | 概要 |
| `features` | string[] | ✓ | 主な機能 |
| `pricing` | string \| "unknown" | ✓ | 料金体系。不明時は `"unknown"` |
| `platforms` | string[] | ✓ | 対応環境/対応エディタ |
| `pros` | string[] | ✓ | 長所 |
| `cons` | string[] | ✓ | 短所 |
| `sources` | Source[] | ✓ | 詳細情報の出典（0件可だが原則付与） |
| `lastUpdated` | string (ISO date) | ✓ | このツール情報の最終調査日 |

**検証ルール**:
- `slug` は `^[a-z0-9-]+$`、全Toolで一意。
- 情報が取れない文字列項目は `"unknown"`、配列項目は空配列＋当該項目を未確認として扱う（推測で埋めない / FR-009）。

## Criterion（評価軸）

ツールを比較する観点。

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `id` | string | ✓ | 一意識別子（例: `ide-integration`） |
| `name` | string | ✓ | 表示名（例: IDE・エディタ統合） |
| `description` | string | ✓ | 評価軸の説明 |
| `order` | number | ✓ | 星取表での表示順 |

凡例（記号の意味）は `criteria.json` のトップレベル `legend` に保持する（下記 Rating の `symbol` 値と対応）。

## Rating（評価）

ある Tool の、ある Criterion に対する評価。星取表の1セル。

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `toolSlug` | string | ✓ | 対象Toolの `slug`（参照） |
| `criterionId` | string | ✓ | 対象Criterionの `id`（参照） |
| `symbol` | enum | ✓ | `◎` / `○` / `△` / `×` / `?`（`?`=情報なし・未確認） |
| `comment` | string | ✗ | 補足コメント |
| `sources` | Source[] | ✓ | この評価の根拠（原則1件以上、不可時は空＋`symbol`=`?`） |
| `lastUpdated` | string (ISO date) | ✓ | 評価の取得日 |

**状態/検証ルール**:
- `toolSlug` と `criterionId` は実在する Tool/Criterion を指す（参照整合性）。
- (`toolSlug`, `criterionId`) の組は一意（1セル1評価）。
- 機能が存在しないツールは空欄にせず `symbol = ×`（エッジケース対応）。
- 根拠が得られない場合は `symbol = ?` とし `sources` 空を許容。

## Source（出典）

調査結果の根拠。

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `url` | string (URL) | ✗ | 参照元URL（Google Custom Search 由来など） |
| `title` | string | ✗ | 参照元タイトル |
| `retrievedAt` | string (ISO date) | ✓ | 取得日（鮮度判断に使用） |

**検証ルール**: `url` か `title` の少なくとも一方を持つ（完全な無出典は不可、ただし `symbol=?` の評価を除く）。

## Recommendation（おすすめ）

利用シナリオに対する推奨。

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `scenario` | string | ✓ | 利用シナリオ（例: 個人開発で予算重視） |
| `recommendedToolSlugs` | string[] | ✓ | 推奨Toolの `slug` 配列（1件以上） |
| `reason` | string | ✓ | 推奨理由 |
| `order` | number | ✓ | 表示順 |

**検証ルール**: `recommendedToolSlugs` の各値は実在する Tool を指す。シナリオは3件以上揃える（SC-005）。

---

## ファイル割り当て（data/）

| ファイル | 内容 |
|---------|------|
| `data/tools.json` | `Tool[]` と `Rating[]`（または Tool 内に ratings を内包）。出典含む。 |
| `data/criteria.json` | `Criterion[]` ＋ `legend`（記号→意味） |
| `data/recommendations.json` | `Recommendation[]` |

> 具体的なJSON形状とフィールド制約は `contracts/tools.schema.json` を正とする。
