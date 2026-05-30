# Quickstart: AIコーディングツール 技術調査・比較サイト

**Feature**: `001-ai-coding-tools-comparison` | **Date**: 2026-05-30

このプロジェクトを動かすための前提・セットアップ・実行手順。実装は `/speckit-tasks` → `/speckit-implement` で具体化される。

## 前提ツール

| 用途 | 必要なもの |
|------|-----------|
| フロントエンド | Node.js 20 LTS, npm |
| 調査パイプライン | Python 3.13, uv（または pip） |
| 検索 | Google Custom Search の APIキー＋検索エンジンID(cx) |
| 調査エージェントのLLM | Claude（Anthropic APIキー もしくは Amazon Bedrock 認証） |

## 環境変数（.env）

`.env.example` をコピーして `.env` を作り、値を埋める（`.env` はコミットしない）。

```dotenv
# Google Custom Search
GOOGLE_API_KEY=your-google-api-key
GOOGLE_CSE_ID=your-search-engine-id

# 調査エージェントのモデル（どちらか）
ANTHROPIC_API_KEY=your-anthropic-key
# または Amazon Bedrock 利用時:
# AWS_REGION=ap-northeast-1
# AWS_ACCESS_KEY_ID=...
# AWS_SECRET_ACCESS_KEY=...
```

## セットアップ

```bash
# 1) 調査パイプライン（Python）
cd research
uv venv && uv pip install -r requirements.txt   # strands-agents, requests 等

# 2) フロントエンド（Next.js）
cd ../frontend
npm install
```

## 実行フロー

```bash
# 1) 調査を実行して data/*.json を生成（1ツール単位を推奨）
cd research
python run_research.py --tool claude-code
python run_research.py --tool cursor
# まとめて: python run_research.py --all

# 2) 生成データのスキーマ検証
python schema/validate.py ../data/tools.json

# 3) フロントをローカル起動（data/ を読み込んで星取表等を表示）
cd ../frontend
npm run dev      # http://localhost:3000

# 4) 本番ビルド（静的生成）
npm run build
```

## 受け入れ確認（spec の Success Criteria と対応）

- トップで4ツール以上 × 5評価軸以上の星取表が表示される（SC-001 / SC-002）。
- 各ツール詳細が定義済み項目を網羅、未充足は「情報なし/未確認」と明示（SC-003）。
- 評価・詳細の95%以上に出典または取得日が付与（SC-004）。
- 用途別おすすめが3シナリオ以上、各々に理由付き（SC-005）。
- ツールを1つ追加してもフォーマットが崩れない（SC-006 / FR-010）。

## 注意

- Google Custom Search は無料枠（1日100クエリ目安）。`--tool` 単位の段階実行＋JSONキャッシュでクォータを節約する。
- APIキー類はログ・生成データに残さない。
