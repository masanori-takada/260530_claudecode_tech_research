# Tasks: AIコーディングツール 技術調査・比較サイト

**Input**: Design documents from `specs/001-ai-coding-tools-comparison/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: 本仕様ではTDDは要求されていないため、テストは最小限（スキーマ検証＋E2Eスモーク）に絞る。網羅的な単体テストは含めない。

**Organization**: タスクはユーザーストーリー単位でグループ化し、各ストーリーを独立して実装・検証できるようにする。

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 並列実行可能（異なるファイル・依存なし）
- **[Story]**: 対応するユーザーストーリー（US1=星取表 / US2=詳細 / US3=おすすめ / US4=調査パイプライン）
- 各タスクに具体ファイルパスを明記

## Path Conventions

- フロント: `frontend/`（Next.js App Router）
- 調査: `research/`（Python / Strands）
- データ: `data/`（構造化JSON）

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: プロジェクトの土台を作る

- [ ] T001 リポジトリ直下に `frontend/` `research/` `data/` のディレクトリ構成を作成（plan.md の Project Structure に準拠）
- [ ] T002 [P] `frontend/` で Next.js 15 (App Router) + React 19 + TypeScript プロジェクトを初期化（`frontend/package.json`, `frontend/tsconfig.json`, `frontend/next.config.js`）
- [ ] T003 [P] `frontend/` に Tailwind CSS を導入・設定（`frontend/tailwind.config.ts`, `frontend/app/globals.css`）
- [ ] T004 [P] `research/` の Python 環境を用意（`research/requirements.txt` に strands-agents・requests 等、`research/pyproject.toml` または venv 手順）
- [ ] T005 [P] ルートに `.env.example` を作成（GOOGLE_API_KEY / GOOGLE_CSE_ID / ANTHROPIC_API_KEY 等、quickstart.md に準拠。実キーは入れない）
- [ ] T006 [P] ルートに `.gitignore` を作成/更新（`.env`, `node_modules/`, `.next/`, Python仮想環境, `__pycache__/`、必要に応じ `.claude/` の機密部分）
- [ ] T007 [P] フロントのlint/format設定（`frontend/.eslintrc`, `frontend/.prettierrc`）

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: 全ユーザーストーリーが依存する共通基盤。**⚠️ このフェーズ完了まで US 実装は開始不可**

- [ ] T008 [P] データ契約スキーマをリポジトリに配置（`specs/.../contracts/tools.schema.json` を参照する形で、`data/` 用に確定）
- [ ] T009 [P] フロントの型定義を作成（`frontend/types/tool.ts`：Tool / Criterion / Rating / Source / Recommendation。data-model.md に準拠）
- [ ] T010 データ読み込みユーティリティを実装（`frontend/lib/data.ts`：`data/tools.json` `data/criteria.json` `data/recommendations.json` を読み型付けして返す）
- [ ] T011 [P] 共通レイアウトとナビゲーションを作成（`frontend/app/layout.tsx`：トップ/詳細/おすすめへの導線）
- [ ] T012 シードデータを作成（`data/criteria.json`：評価軸＋凡例、`data/tools.json`：4ツール×5評価軸の最小ダミー、`data/recommendations.json`：3シナリオ。schema検証を通すこと）。US1〜US3はこのシードで独立実装・テスト可能にする

**Checkpoint**: 型・データ読み込み・シードデータが揃い、各ユーザーストーリーを並行着手できる

---

## Phase 3: User Story 1 - 星取表で横断比較 (Priority: P1) 🎯 MVP

**Goal**: トップページで全対象ツール×評価軸の星取表＋凡例を表示し、横並び比較できる

**Independent Test**: トップを開き、4ツール以上×5評価軸以上のマトリクスと評価記号・凡例が表示されることを確認（SC-001/SC-002）

- [ ] T013 [P] [US1] 評価記号の凡例コンポーネントを実装（`frontend/components/RatingLegend.tsx`：◎○△×? と意味を criteria.json から表示）
- [ ] T014 [P] [US1] 星取表コンポーネントを実装（`frontend/components/ComparisonMatrix.tsx`：行=ツール/列=評価軸、各セルに symbol、comment をツールチップ等で）
- [ ] T015 [US1] トップページを実装（`frontend/app/page.tsx`：lib/data.ts でデータ取得し ComparisonMatrix＋RatingLegend を配置、SSG）
- [ ] T016 [US1] 機能なし＝`×`、未確認＝`?` のセル表現とアクセシビリティ（記号の代替テキスト）を整える（`frontend/components/ComparisonMatrix.tsx`）

**Checkpoint**: User Story 1（星取表）が単体で機能・検証可能 = MVP 達成

---

## Phase 4: User Story 2 - ツール詳細を読む (Priority: P2)

**Goal**: 各ツールの詳細ページで、概要・機能・料金・対応環境・長所短所・出典・取得日を一貫フォーマットで表示

**Independent Test**: いずれか1ツールの詳細を開き、定義済み項目が網羅され、各情報に出典/取得日が付くことを確認（SC-003/SC-004）

- [ ] T017 [P] [US2] ツール詳細コンポーネントを実装（`frontend/components/ToolDetail.tsx`：data-model の Tool 項目を一貫表示、未充足は「情報なし/未確認」明示）
- [ ] T018 [P] [US2] 出典表示コンポーネントを実装（`frontend/components/SourceList.tsx`：url/title/retrievedAt を一覧）
- [ ] T019 [US2] ツール詳細ページを実装（`frontend/app/tools/[slug]/page.tsx`：`generateStaticParams` で全ツール分を SSG、ToolDetail＋SourceList を配置）
- [ ] T020 [US2] 星取表の各ツール名から詳細ページへのリンクを追加（`frontend/components/ComparisonMatrix.tsx`）

**Checkpoint**: User Story 1 と 2 が各々独立して機能する

---

## Phase 5: User Story 3 - 用途別おすすめ (Priority: P2)

**Goal**: 利用シナリオ別の推奨ツールと推奨理由を表示

**Independent Test**: おすすめページを開き、3シナリオ以上それぞれに推奨ツールと理由が紐づくことを確認（SC-005）

- [ ] T021 [P] [US3] おすすめ一覧コンポーネントを実装（`frontend/components/RecommendationList.tsx`：scenario / 推奨ツール / reason を表示、推奨ツールは詳細へリンク）
- [ ] T022 [US3] おすすめページを実装（`frontend/app/recommendations/page.tsx`：recommendations.json を読み RecommendationList を配置、SSG）

**Checkpoint**: User Story 1〜3 がすべて独立して機能する（フロントはシードデータで完成）

---

## Phase 6: User Story 4 - 最新Web情報で調査データを生成 (Priority: P3)

**Goal**: Strands の複数サブエージェントが Google Custom Search で最新情報を取得・統合し、出典付きの `data/*.json` を生成。シードデータを実データに置換する

**Independent Test**: 1ツールに対し `python research/run_research.py --tool <slug>` を実行し、schema検証を通る出典付きデータが生成されることを確認

- [ ] T023 [P] [US4] Google Custom Search クライアントを実装（`research/providers/google_search.py`：contracts/search-provider.md の `search()` 契約、クォータ配慮・鍵はログに出さない）
- [ ] T024 [P] [US4] 出力JSONのスキーマ検証ツールを実装（`research/schema/validate.py`：tools.schema.json で `data/*.json` を検証、CLIで実行可能）
- [ ] T025 [P] [US4] 調査対象とモデル設定を定義（`research/tools.config.json`：対象ツール一覧、`research/config.py`：Strandsの実行モデル=Claude の設定読み込み）
- [ ] T026 [US4] 検索サブエージェントを実装（`research/agents/search_agent.py`：google_search を使い観点別クエリで候補情報を収集）
- [ ] T027 [US4] 観点別アナリストエージェント群を実装（`research/agents/analyst_agents.py`：機能/料金/対応環境/長所短所/評価軸スコアリングを構造化、各値に出典・取得日を付与、未取得は unknown / symbol=?）
- [ ] T028 [US4] オーケストレータを実装（`research/agents/orchestrator.py`：サブエージェント結果を統合、矛盾は両論併記、symbol を ◎○△×? に正規化、既存データの他ツールは保持）
- [ ] T029 [US4] エントリーポイントを実装（`research/run_research.py`：`--tool <slug>` / `--all` / `--out data/`、生成後に validate.py を呼ぶ）
- [ ] T030 [US4] 実データ生成：初期4ツール（claude-code / codex / cursor / antigravity）を調査し `data/tools.json` 等のシードを実データへ置換、schema検証通過を確認

**Checkpoint**: 最新Web情報に基づく出典付きデータでフロントが表示される

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: 全体品質・受け入れ確認

- [ ] T031 [P] E2Eスモークテストを追加（`frontend/tests/e2e/smoke.spec.ts`：トップの星取表・詳細・おすすめが表示されることを Playwright で確認）
- [ ] T032 [P] データ整合性チェックをCIまたはスクリプト化（`research/schema/validate.py` を全 `data/*.json` に対して実行、参照整合性も確認）
- [ ] T033 [P] README とセットアップ手順を整備（ルート `README.md`：quickstart.md を反映、環境変数とクォータ注意）
- [ ] T034 ツール追加手順をドキュメント化し、1ツール追加でフォーマットが崩れないことを確認（SC-006 / FR-010）
- [ ] T035 quickstart.md の受け入れ確認（SC-001〜SC-006）を一通り実行して結果を記録

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: 依存なし、即着手可
- **Foundational (Phase 2)**: Setup 完了に依存。全 US をブロック
- **User Stories (Phase 3〜6)**: Foundational 完了後に着手可
  - US1/US2/US3 はシードデータ（T012）で並行実装・独立テスト可能
  - US4 はフロント完成に依存しない（並行可）が、最終的に T030 でシードを実データへ置換
- **Polish (Phase 7)**: 対象の US が完了後

### User Story Dependencies

- **US1 (P1)**: Foundational 後に着手。他ストーリー非依存（MVP）
- **US2 (P2)**: Foundational 後。星取表からのリンク（T020）以外は独立
- **US3 (P2)**: Foundational 後。独立
- **US4 (P3)**: Foundational 後。フロントとは `data/*.json` 契約経由で疎結合

### Within Each User Story

- モデル/型 → コンポーネント → ページ の順
- US4: provider/検証 → サブエージェント → オーケストレータ → エントリーポイント → 実データ生成

### Parallel Opportunities

- Phase 1 の [P] タスク（T002〜T007）は並行可
- Phase 2 の T008/T009/T011 は並行可（T010・T012 はそれらに依存）
- Foundational 完了後、US1/US2/US3/US4 を別担当で並行可
- 各ストーリー内の [P] コンポーネントは並行可

---

## Parallel Example: User Story 1

```text
# US1 のコンポーネントを並行作成:
Task: "RatingLegend を frontend/components/RatingLegend.tsx に実装"
Task: "ComparisonMatrix を frontend/components/ComparisonMatrix.tsx に実装"
# 両者完成後に page.tsx（T015）で結合
```

---

## Implementation Strategy

### MVP First (User Story 1 のみ)

1. Phase 1: Setup
2. Phase 2: Foundational（シードデータ含む。全ストーリーをブロック）
3. Phase 3: User Story 1（星取表）
4. **STOP & VALIDATE**: 星取表を単体検証 → デモ可能な MVP

### Incremental Delivery

1. Setup + Foundational → 基盤完成
2. US1（星取表）→ 独立検証 → MVP デモ
3. US2（詳細）→ 独立検証 → デモ
4. US3（おすすめ）→ 独立検証 → デモ
5. US4（実調査）→ シードを実データへ置換 → 最新情報で公開

---

## Notes

- [P] = 異なるファイル・依存なし
- [Story] ラベルでタスクとユーザーストーリーを対応付け
- フロント（US1〜3）は最初シードデータで完成させ、US4 で実データに差し替える疎結合設計
- APIキー類は `.env` のみ。生成データ・ログに鍵を残さない
- 各タスクまたは論理グループごとにコミット推奨
- Google Custom Search の無料枠（1日100クエリ目安）に注意し、`--tool` 単位で段階実行
