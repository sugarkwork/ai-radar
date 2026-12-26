---
name: "Build iterative repair loops with Codex"
genre: "article"
url: "https://developers.openai.com/cookbook/examples/codex/build_iterative_repair_loops_with_codex"
published: "2026-05-11"
flags: ["unverified"]
risk_notes: "記事はローカル検査の手順を説明し、外部のベクトルデータベースやホスト型モデル等が要求を受け付けることまでは確認していないと明記している。Codexの一般的な修復能力を示す評価でもない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Yarad_ai/status/2132827538057466151"]
fetched_at: "2026-12-26T11:21:38.442145+00:00"
---

# Build iterative repair loops with Codex

## テーマ

- CodexでPythonの例を一件ずつレビュー・修正し、ローカル検査で残った問題を次のパスへ返す反復修復ループの作り方。

## 著者の主張

- 記事の説明では、Codexが修正操作を選び、プログラムが変更を適用して検査し、合格したケースを以後の対象から外す。記事中の一回の実行例では、検索ケースが最初のパスで合格し、SQL採点が二回目、検索・取得例が三回目で完了したと報告している。著者はこの順序について、fixture内の修正数を反映したもので、Codexの一般的な修復能力の測定ではないとしている。

## 裏取り・注意点

- 記事に示された構成では、修正候補を事前定義したPython操作に限定し、Codexには操作名を選ばせる。入力ダイジェストを検証し、元のセルと許可された編集からスクリプトを再構築する。実行結果、終了コード、出力、未適用の編集を検査した後、別のCodex呼び出しでAPI形状・ローカル設定・教材としての目的を判定する。ケースごとのパス上限は3回。記事はPython 3.14でのオフラインテスト手順と、追加パッケージやAPIアクセスを要しない旨も記載する。ローカル検査は外部サービスの受け入れ可否を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI Cookbook記事「Build iterative repair loops with Codex」。記事内に実装、検査例、制約、実行履歴の説明がある。

## 変更履歴

- 2026-12-26: 初回登録
