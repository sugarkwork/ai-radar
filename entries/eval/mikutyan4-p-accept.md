---
name: "P-Accept"
genre: "eval"
url: "https://github.com/mikutyan4/P-Accept"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はPaperDrawによる論文図の生成を紹介するが、対象READMEはP-Acceptによる採択推定と査読を主要機能として説明する。 元投稿はPaperDrawの図生成を紹介しているが、対象READMEはP-Acceptの論文評価を説明する。4並列の図生成やLaTeXへの自動挿入は確認できない。未公開論文は設定次第でクラウドに送信され、有料API枠を消費する。"
repo: "mikutyan4/P-Accept"
stars: 1696
forks: 100
open_issues: 13
size_kb: 39797
language: "Python"
created: "2026-12-08"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2133562396640002340"]
fetched_at: "2026-12-25T02:54:29.346959+00:00"
---

# P-Accept

## 出来ること

- 論文を同会議の採択論文と比較し、採択確率の推定と修正優先点を出力する。PDF・Markdown・JSONの査読結果を生成する。図表検査では文字サイズ、コントラスト、画像解像度、色覚への配慮、Type 3フォントを報告する。

## 目的・背景

- 投稿前の論文について、科学的価値と証拠の信頼性を評価し、修正箇所を探す。READMEでは採択推定値を提示しているが、実際の採否を保証するものではない。

## 依存関係

- Python 3.10以上とAIモデルへのアクセスが必要。図表の静的検査はモデルを呼び出さず、任意の `--review` は視覚モデルとトークンを使用する。

## 実行条件

- READMEのインストール手順はmacOSとLinux向け。自動モデル選択では設定済みAPIの有料枠を使用する場合がある。クラウド評価時には論文本文やページ画像が送信される可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、仮想環境を作成・有効化して `python -m pip install -e .` を実行する。`p-accept evaluate --candidate ./draft.pdf --venue ICLR --year 2027 --out ./report.pdf` で評価する。図表のみなら `p-accept figures --candidate ./draft.pdf --html` を使う。

## 変更履歴

- 2026-12-25: 初回登録
