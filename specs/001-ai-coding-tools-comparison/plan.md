# Implementation Plan: AIコーディングツール 技術調査・比較サイト

**Branch**: `001-ai-coding-tools-comparison` | **Date**: 2026-05-30 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-ai-coding-tools-comparison/spec.md`

## Summary

AIコーディングツール（Claude Code / Codex / Cursor / Antigravity ほか）の星取表・詳細・おすすめを閲覧できる公開サイトを構築する。コンテンツは2層構成で生成・提供する:

1. **調査パイプライン（バックエンド/ビルド時）**: Strands Agents による複数サブエージェントが、Google Custom Search JSON API で最新Web情報を取得し、観点ごとに調査・統合して、出典付きの構造化JSON（`data/tools.json` ほか）を生成する。
2. **フロントエンド（閲覧側）**: Next.js (App Router) + React + TypeScript が、その構造化JSONを読み込み、星取表・ツール詳細・用途別おすすめを静的生成（SSG）で表示する。

調査（事実取得＝Google検索、思考・統合＝Strandsエージェント）と表示（Next.js）を分離することで、出典の明確化（FR-006）と、ツール追加時のフォーマット維持（FR-010）を両立する。

## Technical Context

**Language/Version**:
- フロントエンド: TypeScript 5.x / Node.js 20 LTS
- 調査パイプライン: Python 3.13

**Primary Dependencies**:
- フロントエンド: Next.js 15 (App Router), React 19, Tailwind CSS 3
- 調査: Strands Agents (Python SDK), Google Custom Search JSON API クライアント, Strandsエージェントの実行モデルは Claude（Anthropic API もしくは Amazon Bedrock 経由）

**Storage**: データベースは持たない。調査結果はリポジトリ内の構造化JSON（`data/tools.json` ほか）としてファイル管理。フロントはビルド時にこのJSONを読む。

**Testing**:
- フロントエンド: Vitest（ユニット）+ Playwright（E2E/表示確認）
- 調査パイプライン: pytest（スキーマ検証・統合ロジック）

**Target Platform**: モダンブラウザ（PC/モバイル）。配信は静的ホスティング（Vercel もしくは静的エクスポートを GitHub Pages 等）。

**Project Type**: Web application（frontend + データ生成パイプライン）

**Performance Goals**:
- 星取表の初回表示まで30秒以内（SC-001）※実体は静的生成のため通常は数秒以内
- 主要ページの Lighthouse パフォーマンス 90+ を目標

**Constraints**:
- APIキー（Google Custom Search の API キー＋検索エンジンID、Strandsモデル用のキー）は環境変数で管理し、リポジトリにコミットしない。
- Google Custom Search の無料枠（1日100クエリ）を考慮し、調査はオンデマンド実行＋結果キャッシュ（JSON）で運用。
- 情報が取得できない項目は「情報なし/未確認」と明示し推測しない（FR-009）。

**Scale/Scope**: 初期は4ツール以上 × 5評価軸以上（SC-002）。ツール・評価軸は段階的に追加可能な設計。ページ数は数十規模を想定。

## Constitution Check

*GATE: Phase 0 前に通過必須。Phase 1 後に再チェック。*

`.specify/memory/constitution.md` は現在テンプレートのまま（プロジェクト原則が未定義）。したがって強制ゲートは存在しない（**PASS — 制約なし**）。

ただし暫定の自己規律として以下を採用する（後日 `/speckit-constitution` で正式化を推奨）:
- **シンプルさ優先（YAGNI）**: 初期はDBやCMSを導入せず、JSON＋静的生成で最小構成。
- **出典トレーサビリティ**: すべての評価・事実に出典/取得日を保持（仕様の中核価値）。
- **データと表示の分離**: 調査パイプラインとフロントエンドを疎結合に保つ（契約はJSONスキーマ）。

→ Phase 1 後の再チェックでも、上記方針に反する複雑性の追加はなく **PASS**。

## Project Structure

### Documentation (this feature)

```text
specs/001-ai-coding-tools-comparison/
├── plan.md              # This file (/speckit-plan output)
├── research.md          # Phase 0 output（技術選定の決定記録）
├── data-model.md        # Phase 1 output（エンティティ定義）
├── quickstart.md        # Phase 1 output（セットアップ手順）
├── contracts/           # Phase 1 output（データ/インターフェース契約）
│   ├── tools.schema.json        # 構造化データのJSONスキーマ
│   ├── search-provider.md       # Google Custom Search 連携の契約
│   └── research-agents.md       # Strandsサブエージェントの入出力契約
└── tasks.md             # Phase 2 output（/speckit-tasks で生成・本コマンドでは未作成）
```

### Source Code (repository root)

```text
frontend/                      # Next.js (App Router) アプリ
├── app/
│   ├── page.tsx               # トップ（星取表）
│   ├── tools/[slug]/page.tsx  # ツール詳細
│   └── recommendations/page.tsx # 用途別おすすめ
├── components/
│   ├── ComparisonMatrix.tsx   # 星取表
│   ├── RatingLegend.tsx       # 評価記号の凡例
│   ├── ToolDetail.tsx         # ツール詳細表示
│   └── RecommendationList.tsx # おすすめ一覧
├── lib/
│   └── data.ts                # data/*.json の読み込み・型付け
├── types/
│   └── tool.ts                # Tool/Criterion/Rating/Recommendation 型
└── tests/                     # Vitest + Playwright

research/                      # Strands 調査パイプライン (Python)
├── agents/
│   ├── orchestrator.py        # サブエージェントの統括・統合
│   ├── search_agent.py        # Google Custom Search を使う検索担当
│   └── analyst_agents.py      # 観点別の調査サブエージェント群
├── providers/
│   └── google_search.py       # Custom Search JSON API クライアント
├── schema/
│   └── validate.py            # 出力JSONのスキーマ検証
├── run_research.py            # エントリーポイント（ツール単位/一括）
└── tests/                     # pytest

data/                          # 調査パイプラインの出力（フロントの入力）
├── tools.json                 # ツール・評価・出典の統合データ
├── criteria.json              # 評価軸の定義と凡例
└── recommendations.json       # 用途別おすすめ

.env.example                   # 必要な環境変数のひな形（キーは入れない）
```

**Structure Decision**: 「データ生成パイプライン（`research/` + `data/`）」と「閲覧フロントエンド（`frontend/`）」を分離した Web application 構成を採用。両者の結合点は `data/*.json` とそのJSONスキーマ（`contracts/tools.schema.json`）に限定する。これにより、調査側の技術（Strands/Python）と表示側（Next.js/TS）を独立して進化させられ、ツール追加時もフォーマットが崩れない（FR-010）。

## Complexity Tracking

> Constitution に違反する複雑性はないため記載なし。

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| （なし） | — | — |
