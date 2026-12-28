---
name: "KVBits"
genre: "model-serving"
url: "https://github.com/hashgrid-labs/kvbits"
repo: "hashgrid-labs/kvbits"
license: "unknown"
stars: 77
language: "Python"
created: "2026-12-24"
updated: "2026-12-27"
forks: 15
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 3253
archived: false
flags: ["unverified"]
risk_notes: "圧縮率、精度、速度、同時実行数はREADMEに記載された作者側のベンチマーク結果で、独立した再現確認はしていない。READMEは同時prefillで追加メモリが必要になる場合があると記載している。LICENSE本文の条件は提示されたREADME抜粋では確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137182382856012094"]
fetched_at: "2026-12-28T02:41:06.817364+00:00"
---

# KVBits

## 出来ること

- READMEによると、全レイヤーのKeyとValueをトークンごとに共有int4コードへ圧縮し、融合CUDA online-softmax kernelでコード空間のまま注意計算する。READMEは、Hugging Face Transformersの`model.generate()`に`kvbits.KVBitsCache`を接続でき、モデル重みのパッチは不要と説明している。圧縮率・精度・速度の数値はREADME掲載の作者側評価。

## 目的・背景

- 長文脈LLM推論でKV cacheがGPUメモリを圧迫する問題を対象とする。READMEは、Qwen3-4Bで2 KB/token、bf16比72倍圧縮、LongBench平均56.91（bf16比99.30%）、32k RULER 85.0%と報告している。これらはREADMEに記載された結果で、独立実測ではない。

## 依存関係

- README記載の必須依存はPython 3.10以上、PyTorch 2.5以上、Triton 3.0以上、Transformers 4.48以上。LongBench、RULER、データセット読み込み向けに`.[eval]`の追加インストール手順もある。

## 実行条件

- READMEは融合CUDA kernelとNVIDIA GPUを使う構成を説明している。README記載の24 GB NVIDIA L4ベンチマークでは、Qwen3-4Bの32k定常デコード容量をB=169（23.02 GB）と報告し、同時prefillでは追加メモリが必要になる場合があるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順は`pip install -e .`でインストールし、Pythonから`import kvbits`、`kvbits.register_attention()`を実行、`kvbits.Codec.from_pretrained("lucianbicsi/kvbits-qwen3-4b", device="cuda")`でcodecを読み込む流れ。READMEの利用例は続けてTransformersのtokenizerとモデルをロードし、`model.generate()`へ接続する。

## 変更履歴

- 2026-12-28: 初回登録
