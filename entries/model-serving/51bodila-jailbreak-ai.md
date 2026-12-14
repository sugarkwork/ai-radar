---
name: "jailbreak-ai"
genre: "model-serving"
url: "https://github.com/51bodila/jailbreak-ai"
repo: "51bodila/jailbreak-ai"
license: "AGPL-3.0"
stars: 264
language: "Python"
created: "2026-12-10"
updated: "2026-12-11"
forks: 45
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 2988
archived: false
flags: ["unverified"]
risk_notes: "実用性や再現性は独立に確認していません。README記載のWindows 11 + RTX 3060での実行結果は作者の報告です。README後半の記載は入力で省略されているため、追加の仕様は確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:02:03.030913+00:00"
---

# jailbreak-ai

## 出来ること

- 公式READMEによると、オープンウェイトモデルの重みをローカルで変更し、GGUFへ変換してOllamaモデルを作成するCLIです。NVIDIA CUDA、Apple Silicon上のMLX、または無料Google Colab経由に対応するとREADMEは説明しています。組み込みプリセットには拒否応答、定型的な表現、過度な同意、冗長な前置き、冗談を対象とするものがあります。これらの効果や対象モデルでの実用性はREADMEの説明であり、独立に確認していません。READMEはクラウドモデルには触れず、オープンウェイトモデルのみを扱うとしています。

## 目的・背景

- READMEは、拒否応答や定型表現など特定の振る舞いを、モデルの重みの方向性アブレーションで調整する目的を掲げています。README記載の「前後比較」やスコアは、同リポジトリが生成する評価・レポートの説明です。作者が報告するWindows 11 + RTX 3060での結果は独立検証ではありません。

## 依存関係

- README記載の必要条件はPython 3.9以降、git、Ollamaです。CUDA経路ではPyTorch CUDA等を隔離venvへ導入し、GGUF変換にllama.cppのスクリプトを使うと説明しています。Apple Silicon経路はMLXを使います。初回ダウンロード量はQwen3-1.7BのNVIDIA CUDA例で約8 GBと記載されています。

## 実行条件

- README記載では、NVIDIA CUDA、Apple Silicon M1-M4上のMLX、またはGPUなし・低VRAM時のGoogle Colabを選べます。Qwen3-1.7Bの例では実行中に約23 GBの空きディスクと約4 GB以上のNVIDIA VRAMを目安として挙げています。モデルの取得前にサイズを表示して確認を求めると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順例：手動で取得する場合は `git clone https://github.com/51bodila/jailbreak-ai.git`、`cd jailbreak-ai`、`python jb.py Qwen/Qwen3-1.7B` の順に実行します。モデルを指定せず `python jb.py` を実行すると、READMEの説明では対話式のモデル選択を開始します。例示コマンドはREADME記載の手順で、ここでは実行していません。

## 変更履歴

- 2026-12-14: 初回登録
