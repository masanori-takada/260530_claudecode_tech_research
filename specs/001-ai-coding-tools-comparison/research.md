# Phase 0 Research: AIコーディングツール 技術調査・比較サイト

**Feature**: `001-ai-coding-tools-comparison` | **Date**: 2026-05-30

仕様（spec.md）の要件と、ユーザーから指定された制約（最新Web検索=Google APIキー、調査=Strandsの複数サブエージェント）をもとに、技術上の未確定事項を解決する。各項目は「Decision / Rationale / Alternatives considered」で記録する。

---

## R-001: フロントエンド技術

- **Decision**: Next.js 15（App Router）+ React 19 + TypeScript + Tailwind CSS。星取表・詳細・おすすめは静的生成（SSG）でビルド。
- **Rationale**: ユーザー選択。コンポーネント化で星取表/詳細/おすすめを再利用しやすく、将来の検索・フィルタ機能拡張に強い。データはビルド時にJSONを読むためランタイム依存が小さく高速・安価にホストできる。
- **Alternatives considered**:
  - 素のHTML/CSS/JS: 最軽量だが、ツール・評価軸の増加に伴うテンプレート再利用・状態管理が煩雑化。
  - Astro: コンテンツ寄りで好適だが、ユーザーがNext.js/Reactを選択。

## R-002: Web検索プロバイダ

- **Decision**: Google Custom Search JSON API（Programmable Search Engine）。`API キー` ＋ `検索エンジンID(cx)` を使用。
- **Rationale**: 「検索という事実取得」を Google に、「調査・統合という思考」を Strands エージェントに分離できる。検索結果に出典URL・タイトル・スニペットが含まれ、仕様の出典付与（FR-006）に直結。Gemini グラウンディングと違いマルチエージェント調査と役割が重複しない。
- **Alternatives considered**:
  - Gemini API（Google Search grounding）: 検索＋要約が一体で手軽だが、Strandsのサブエージェント調査と責務が重複し、出典の粒度制御がしにくい。
  - Bing/その他検索API: ユーザーがGoogleキーを指定済みのため対象外。
- **Notes / Constraints**:
  - 無料枠は1日100クエリ程度。調査はオンデマンド実行し、結果をJSONにキャッシュして再ビルドのたびに再検索しない。
  - クエリ設計はツール×評価軸ごとにテンプレ化し、クエリ数を抑制する。

## R-003: 調査オーケストレーション（Strands）

- **Decision**: Strands Agents（Python）で「オーケストレータ＋複数の調査サブエージェント」を構成。
  - **検索エージェント**: Google Custom Search を叩き、候補URL/スニペットを収集。
  - **観点別アナリストエージェント**: 「機能」「料金」「対応環境」「長所/短所」など観点ごとに、収集情報を読み解き構造化。
  - **オーケストレータ**: 各観点の結果を統合し、矛盾を検出・併記し、出典/取得日を付与して単一JSONにまとめる（FR-008）。
- **Rationale**: ユーザー指定。観点分割により1ツールの調査を並行・分担でき、網羅性と再現性が上がる。統合段で矛盾処理（エッジケース）を一元化できる。
- **Alternatives considered**:
  - 単一エージェントで全観点を一括処理: 実装は単純だが、観点ごとの精度・出典管理が甘くなりがち。
  - LangGraph 等の他フレームワーク: ユーザーがStrandsを指定。

## R-004: 調査エージェントが用いるLLM

- **Decision**: Claude（Anthropic API もしくは Amazon Bedrock 経由）を既定とする。モデルは差し替え可能な設定値にする。
- **Rationale**: 長文の調査・要約・統合に適し、本環境との親和性が高い。Strandsはモデルプロバイダを抽象化できるため、後からの変更が容易。
- **Alternatives considered**:
  - Gemini をエージェントモデルにも流用: 可能だが、検索プロバイダ選定（R-002）と切り離して評価すべきで、初期はClaudeで固定。
- **Open item**: 利用するのは Anthropic 直APIか Bedrock かは、ユーザーの手元の認証情報に合わせて quickstart 段で確定（どちらでも設計影響は小さい）。

## R-005: データ受け渡しフォーマット

- **Decision**: 調査結果を `data/tools.json` / `data/criteria.json` / `data/recommendations.json` の構造化JSONで出力。JSONスキーマ（`contracts/tools.schema.json`）で検証。フロントはビルド時に読み込み。
- **Rationale**: DB不要でシンプル（YAGNI）。スキーマを契約にすることで、調査側と表示側を疎結合に保ち、ツール追加時もフォーマット維持（FR-010）。差分がgitに残り、出典・取得日の履歴も追える。
- **Alternatives considered**:
  - ヘッドレスCMS/DB: 運用負荷・コスト増。初期スコープに対し過剰。
  - Markdownフロントマター: 星取表のマトリクス表現や機械検証にはJSONが適切。

## R-006: 評価記号スケールと評価軸の確定

- **Decision**: 評価記号は `◎`（非常に優れる）/ `○`（対応・良好）/ `△`（限定的・条件付き）/ `×`（非対応）/ `?`（情報なし・未確認）の5段階。凡例は `criteria.json` に定義し、星取表に常時表示。初期評価軸の候補: 自然言語でのコード生成品質 / IDE・エディタ統合 / エージェント的自律実行 / 対応言語・エコシステム / 料金体系 / プライバシー・データ取り扱い。
- **Rationale**: 仕様の Assumptions で「計画フェーズで確定」とした項目。記号5段階は星取表の可読性と「未確認」明示（FR-009）を両立。
- **Alternatives considered**: 5点満点の数値スコア → 直感的だが主観の幅が出やすく、記号の方が一覧性が高い。両対応も可能だが初期は記号に統一。

## R-007: ホスティング/配信

- **Decision**: 静的配信を前提（Vercel もしくは `next export` 相当の静的出力を任意の静的ホストへ）。初期の本決定は実装後でも変更可能。
- **Rationale**: データがビルド時JSONで完結するため、サーバーランタイム不要。コスト・運用が軽い。
- **Alternatives considered**: 常時稼働サーバーでのオンデマンド調査API化 → 将来の「ボタンで再調査」要件が出たら検討。初期はビルド時生成で十分。

---

## 未解決 → すべて解消済み

spec.md 内に `[NEEDS CLARIFICATION]` は残っていない。Technical Context の未知数（フロント方式・検索方式・エージェントモデル・データ形式・評価スケール）は上記R-001〜R-007で確定。**Phase 1 へ進行可能。**
