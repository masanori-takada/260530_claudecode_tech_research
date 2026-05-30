# Contract: 調査エージェント（Strands マルチエージェント）

**Feature**: `001-ai-coding-tools-comparison`

Strands Agents による調査オーケストレーションの入出力契約。実装は `research/agents/`、エントリーは `research/run_research.py`。

## 構成

```text
run_research.py
   └─ Orchestrator（統括）
        ├─ SearchAgent       … google_search.search() で候補情報を収集
        ├─ AnalystAgent[機能]
        ├─ AnalystAgent[料金]
        ├─ AnalystAgent[対応環境]
        ├─ AnalystAgent[長所/短所]
        └─ AnalystAgent[評価軸スコアリング]
```

- 実行モデル: Claude（Anthropic API もしくは Amazon Bedrock 経由）。環境変数で切替・モデル指定。
- 各 AnalystAgent は担当観点のみを処理し、根拠（Source）を必ず添えて返す。

## エントリーポイント契約

```text
run_research.py --tool <slug> [--all] [--out data/]
```

- **入力**: 対象ツールの `slug`（または `--all` で対象一覧を一括）。対象一覧は設定ファイル（例 `research/tools.config.json`）で管理。
- **処理**:
  1. Orchestrator が SearchAgent を使い各観点向けクエリを実行（クエリは観点ごとにテンプレ化、件数を抑制）。
  2. 各 AnalystAgent が収集情報から担当項目を構造化（値＋出典＋取得日）。
  3. Orchestrator が観点結果を統合。観点間で矛盾する場合は両論併記し注記（エッジケース）。symbol を `◎/○/△/×/?` に正規化。
  4. `data/tools.json` 等に出力する前に `research/schema/validate.py` で `contracts/tools.schema.json` 検証。
- **出力**: `tools.schema.json` に適合する `data/tools.json` / `data/criteria.json` / `data/recommendations.json`。

## エージェント出力の契約（1ツール分）

- すべての評価（Rating）は `symbol` を持ち、`?` 以外は `sources` を1件以上含む。
- 取得不能な項目は文字列なら `"unknown"`、評価なら `symbol=?`。**推測で補完しない（FR-009）**。
- 各 Source は取得日（`retrievedAt`）を持つ（鮮度判断 / SC-004）。
- 既存 `data/*.json` を上書き更新する際、対象ツール以外のエントリは保持する（部分更新でフォーマットを壊さない / FR-010）。

## 非機能・運用

- 冪等性: 同じ入力で再実行しても、出典・取得日以外の構造は安定して再現できることを目標。
- コスト: 検索クォータ（search-provider 契約）とLLM呼び出し回数を観点数×ツール数で見積り、`--tool` 単位の段階実行を基本とする。
- 機密: APIキー類は環境変数のみ。生成物・ログに鍵を残さない。
