---
name: "Koyori"
genre: "model-serving"
url: "https://github.com/05yuki/koyori"
repo: "05yuki/koyori"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-11-29"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 84
commit_cadence: "daily"
commits_90d: 84
size_kb: 2068
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値・精度結果は独立実測で確認していません。提示されたREADMEは途中で切れているため、末尾の内容は確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ay_novel/status/2131967443535040651"]
fetched_at: "2026-12-27T04:01:28.646782+00:00"
---

# Koyori

## 出来ること

- 公式READMEでは、KoyoriをBF16重み向けのlossless 12-bit (`p12`) 形式、カーネル群、PyTorch向け透過MODとして説明しています。対象としてPyTorch/Hugging Face、vLLM、Vulkan、Metalなどを挙げ、`koyori.fold_model()`で対象の`nn.Linear`層を`P12Linear`に置き換える例を掲載しています。

## 目的・背景

- READMEは、モデルチェックポイントをBF16のまま扱い、対象重みをオンザフライで12-bitにパックする設計を説明しています。作者は重みあたり約25%のメモリ削減、オフライン変換・キャリブレーション不要と述べています。これらの効果はREADME上の説明で、独立実測ではありません。

## 依存関係

- READMEのCUDA・vLLM向け導入説明では、CUDA対応PyTorch、NVIDIA GPU、`nvidia-smi`、`nvcc`を含むCUDA Toolkit、OpenMP対応ホストコンパイラを挙げています。Vulkan・Metalの例では`numpy`と`wgpu==0.33.0`のインストールコマンドを掲載しています。

## 実行条件

- CUDAカーネルとvLLM向けの開始条件としてPython 3.10以上が記載されています。READMEにはApple MPS/Metal、CPU、Vulkanもバックエンドとして記載があります。個別機能の対応条件はバックエンドごとに異なり、READMEに明記された条件の範囲で確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順は、`git clone https://github.com/05yuki/koyori.git`、`cd koyori`、`./setup.sh`です。PyTorchで利用する例では、BF16モデルを読み込み、`koyori.fold_model(model, exclude=("lm_head",))`を呼び出します。CUDA・vLLM向けにはCUDA対応PyTorch等の事前条件が記載されています。

## 変更履歴

- 2026-12-27: 初回登録
