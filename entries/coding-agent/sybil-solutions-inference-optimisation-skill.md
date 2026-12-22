---
name: "inference-optimisation-skill"
genre: "coding-agent"
url: "https://github.com/sybil-solutions/inference-optimisation-skill"
repo: "sybil-solutions/inference-optimisation-skill"
license: "MIT"
stars: 3823
language: "Python"
created: "2026-11-16"
updated: "2026-12-04"
forks: 350
open_issues: 45
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者側の測定結果として掲載されている。リンク先の生データや再現条件の詳細は今回確認していないため、独立に検証された結果として扱わないこと。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134358111917945179"]
fetched_at: "2026-12-21T17:44:55.506545+00:00"
---

# inference-optimisation-skill

## 出来ること

- READMEによると、ローカルLLMサーバーのデコード、並列デコード、投機的デコード、prefill、KVキャッシュ容量、起動時間、初回トークンまでの時間を対象に、理論上限の算出、ベースライン計測、設定変更、対照条件との比較、長文脈での安定性確認を進めるエージェントスキル。OpenAI互換サーバー用のベンチマーク、理論上限計算、実行キュー、メモリ計測スクリプトも含む。READMEの速度向上値は作者側の測定報告。

## 目的・背景

- READMEでは、単発の設定変更による見かけの改善を避け、理論上限と交互に実行する対照計測を使い、失敗を含む結果を記録して、長文脈の検索と負荷試験を通過した構成を選ぶ方針を説明している。

## 依存関係

- READMEによると、ベンチマーク・理論上限計算のPythonスクリプトは標準ライブラリのみを使い、実行キューはbash。

## 実行条件

- READMEではClaude CodeおよびSKILL.md形式のスキルを読み込むエージェントで利用できるとしている。エージェントを使わない場合は、同梱のPython・bashスクリプトを実行する手順も記載。OSや必要な各種ツールのバージョン条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタート例では、(1) `ceiling.py` に同梱のJSON例を渡して理論上限を計算、(2) 既存サーバー用設定を `configs/base.json` にコピーして `base_url` とモデルを編集、(3) `bench.py run` で計測、(4) `queue.sh base cand base` で対照を交互実行、(5) `bench.py show` で記録を表示する。

## 変更履歴

- 2026-12-22: 初回登録
