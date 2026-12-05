---
name: "llm-psicotest"
genre: "eval"
url: "https://github.com/msalsas/llm-psicotest"
repo: "msalsas/llm-psicotest"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-30"
updated: "2026-11-10"
forks: 0
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 425
archived: false
flags: ["unverified"]
risk_notes: "READMEで比較結果を確認できる範囲は提示資料が末尾で途切れているため不明。評価結果の解釈や各モデルでの実効性は利用するサーバー、モデル、設定に依存する。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119931051661295685"]
fetched_at: "2026-11-26T07:18:54.281650+00:00"
---

# llm-psicotest

> 出典の確認日時: 2026-11-26 07:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- OpenAI互換の/chat/completionsエンドポイントを通じて、LLMの推論能力と複数ターンにわたる指示保持を評価する。38ターンのバッテリーには状態追跡、算術、制約充足、論理、誤り検出、迎合性、指示連鎖、文章生成などが含まれる。採点は計算した正解キーを使うプログラムで行い、LLM審査員は使わない。実行ごとにJSONLの記録と集計report.jsonを出力する。

## 目的・背景

- READMEは本ツールを、ローカルサーバーや量子化モデルを含む、OpenAI互換エンドポイントで提供されるLLM向けの比較器・欠陥検出器と説明している。品質ゲートではなく、合否のしきい値も定義していない。

## 依存関係

- READMEによると実行時依存関係はなく、Python標準ライブラリのみを使う。インストールにはPython 3.11以上が必要。

## 実行条件

- OpenAI互換サーバーのベースURL、リクエストに使うモデル名、seedが必要。APIキーは環境変数から読み込む。認証を無視するローカルサーバーでも空でないキー値が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上の環境でリポジトリを取得して `python3 -m pip install -e .` を実行し、`PSICOTEST_API_KEY` を設定して `psicotest run --base-url <サーバーURL> --model <モデル名> --seed 7` を実行する。インストールせず `tools/run_live.py` を使う方法もREADMEに記載されている。

## 変更履歴

- 2026-12-05: 初回登録
