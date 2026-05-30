# Contract: Web検索プロバイダ（Google Custom Search JSON API）

**Feature**: `001-ai-coding-tools-comparison`

調査パイプラインが最新Web情報を取得するための外部インターフェース契約。実装は `research/providers/google_search.py`。

## 目的

ツール×評価軸に関する検索クエリを投げ、出典付きの検索結果（URL/タイトル/スニペット）を取得する。取得結果は Strands のサブエージェントが読み解く一次情報源となる。

## 外部API

- **エンドポイント**: `GET https://www.googleapis.com/customsearch/v1`
- **必要な認証情報（環境変数）**:
  - `GOOGLE_API_KEY` … Custom Search 用 APIキー
  - `GOOGLE_CSE_ID` … 検索エンジンID（cx）
- **主要パラメータ**: `key`, `cx`, `q`（クエリ）, `num`（最大10）, `dateRestrict`（任意, 例 `m6` で直近6か月）

## 内部インターフェース（Python）

```python
@dataclass
class SearchResult:
    url: str
    title: str
    snippet: str
    retrieved_at: str  # ISO date

def search(query: str, *, num: int = 5, date_restrict: str | None = None) -> list[SearchResult]:
    """Google Custom Search を1回呼び、結果を正規化して返す。"""
```

## 振る舞いの契約

- **入力**: 空でないクエリ文字列。`num` は 1..10。
- **出力**: `SearchResult` のリスト（0件あり得る）。各要素は `url` と `title` を必ず持ち、`retrieved_at` に取得日を入れる。
- **出典への変換**: 各 `SearchResult` は data-model の `Source`（url/title/retrievedAt）へそのまま写像できる。
- **レート/クォータ**: 無料枠（1日100クエリ目安）を超えないよう、呼び出し側でクエリ数を集約・キャッシュする。429/クォータ超過時はリトライせず明示エラーを返す。
- **失敗時**: ネットワーク/認証エラーは例外送出。呼び出し側（エージェント）は当該項目を「情報なし/未確認（symbol=?）」として扱い、推測で埋めない（FR-009）。
- **禁止事項**: APIキー・CSE IDをログや生成データに出力しない。
