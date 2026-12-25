---
name: "NexteraBERTv2.cpp"
genre: "model-serving"
url: "https://github.com/Rikka-Botan/NexteraBERTv2.cpp"
repo: "Rikka-Botan/NexteraBERTv2.cpp"
license: "MIT"
stars: 0
language: "C++"
created: "2026-12-18"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 482
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/peony__snow/status/2136056757114089475"]
fetched_at: "2026-12-25T18:15:33.361723+00:00"
---

# NexteraBERTv2.cpp

## 出来ること

- NexteraBERT v2の量子化GGUFを使い、C++のCPUランタイムで推論できます。READMEには、masked-LM、GLUE/JGLUE分類、MS MARCO文埋め込みの各種モデルに対応するとあります。PythonバインディングやCLIから実行でき、分類ではclassify/logits、埋め込みではencode、エンコーダーではfill_maskを利用する例が掲載されています。

## 目的・背景

- NexteraBERT v2をggmlベースのC++で実行し、PyTorchを実行時に必要としないCPU推論を提供するリポジトリです。READMEの速度・精度数値はリポジトリ作者が記載した測定結果です。

## 依存関係

- C++ビルドにはCMakeを使用します。READMEの導入例では、変換・Pythonバインディング用にnumpy、safetensors、gguf、huggingface_hub、tokenizers、検証・ベンチマーク用にtorch、transformers、datasets、scipyをpipで導入しています。

## 実行条件

- READMEによるとランタイムはAVX2対応のx86-64 CPUが必要で、CPUが対応する場合はAVX-VNNIを使用します。量子化GGUFを実行するC++経路ではPyTorchは実行時に不要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`cmake -B build -DCMAKE_BUILD_TYPE=Release`と`cmake --build build --config Release -j`でビルドし、`python/convert_hf_to_gguf.py`でHugging FaceのチェックポイントをF32 GGUFへ変換、`nexterabertv2-quantize`でQ4_K_Mへ量子化します。その後、`python/verify.py`でPyTorch fp32モデルとの比較を実行します。C++ランタイムではPythonから`NexteraBERTv2("models/NexteraBERTv2-tiny-Q4_K_M.gguf")`のように読み込めます。

## 変更履歴

- 2026-12-25: 初回登録
