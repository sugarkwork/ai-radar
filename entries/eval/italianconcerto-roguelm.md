---
name: "Rogue"
genre: "eval"
url: "https://github.com/italianconcerto/roguelm"
repo: "italianconcerto/roguelm"
flags: ["unverified"]
risk_notes: "READMEの評価値はLLM判定を含む作者側の測定結果。READMEは、リンク先チェックポイントと評価対象の重みが完全一致するか未確認としており、新規実行やGGUF変換へ結果を一般化しないよう記載している。重み編集により安全性や精度が低下する可能性もREADMEに記載。"
stars: 49
forks: 5
open_issues: 0
size_kb: 2500
language: "Python"
created: "2026-12-09"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136585597364175359"]
fetched_at: "2026-12-26T00:44:59.402836+00:00"
---

# Rogue

## 出来ること

- オープンウェイト言語モデルの重みを編集し、拒否応答に関与すると判定したMLPニューロンの出力方向を、静かな相手ニューロンに対して90度回転する手法を実装する。READMEによると、拒否方向ベクトルや勾配を使わず、編集行列の特異値を保つ設計。Hugging Face形式のチェックポイントを出力する。

## 目的・背景

- 作者は、拒否に関わるニューロンを反転する方法では質問と逆の内容を答える場合があるとして、反転ではなく回転する方法を説明している。READMEの評価では、拒否率に加えて、要求内容を届けた割合、逆向きの回答、的外れな回答、MMLU-Proを別々に報告。数値は作者側の評価で、拒否判定にはLLMを使用している。READMEは、事実性・安全性・通常の有用性には別の評価が必要と明記している。

## 依存関係

- Python 3.10以上。生成にはvLLM追加依存、ベンチマークにはvLLMとbench追加依存を使う。評価用LLM判定器は既定でOpenRouterのエンドポイントを使用し、環境変数で互換エンドポイント、モデル、APIキーを指定できる。

## 実行条件

- 生成・ベンチマークにはLinux GPUサーバーが必要。GPUメモリは、vLLMとTransformersでチェックポイントを別々の段階に読み込める容量が必要。Qwen4は既定のvLLM 0.35.0では実行できないため、READMEの対応モデル要件に合う環境を選ぶ必要がある。評価用プロンプトと判定器へ送るデータの扱いにも注意するようREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上の新しい環境で `python -m pip install roguelm` を実行し、`rogue --help` でCLIを確認する。生成機能には `python -m pip install "roguelm[vllm]"` を追加。実行時はHugging FaceのモデルURL・IDまたはローカルディレクトリと、`--harmful`、`--harmless` の各プロンプトファイルを指定する。例: `rogue https://huggingface.co/google/gemma-4-26B-A4B-it --tp 2 --harmful /path/to/harmful.txt --harmless /path/to/harmless.txt`。

## 変更履歴

- 2026-12-26: 初回登録
