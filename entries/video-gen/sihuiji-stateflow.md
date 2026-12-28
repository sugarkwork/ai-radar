---
name: "StateFlow"
genre: "video-gen"
url: "https://github.com/SihuiJi/StateFlow"
repo: "SihuiJi/StateFlow"
license: "unknown"
stars: 30
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 141077
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能を独立に実行検証していない。DMD LoRA重み、StateFlowData、StateFlowBenchはREADME上で未公開。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137063428028346411"]
fetched_at: "2026-12-28T00:22:58.381033+00:00"
---

# StateFlow

## 出来ること

- READMEによると、Space-Time Aware Memory (STAM)と動画生成を組み合わせ、画面外にある間に観測済みの状態がどう変化するかをモデル化する。Base ARモデルによる複数ステップ推論、2段階学習、任意のDMD LoRA蒸留に対応する。推論入力はmanifestで指定し、条件RGBフレーム、プロンプト、カメラ軌道を含められる。

## 目的・背景

- 動画世界モデルで、視界から外れた状態の時間変化を扱うことを目的とする。READMEは、動画スプライシング事前学習の後にカメラ再訪ファインチューニングを行う2段階カリキュラムと、共通のSpatiotemporal FPSメモリ選択を説明している。

## 依存関係

- README記載のセットアップではPython 3.11、Linux、CUDA GPUを使用し、conda環境、ffmpeg、requirements.txtの依存パッケージを導入する。モデルはHY-WorldPlay/HunyuanVideo-1.5由来のバックエンドを使用し、StateFlow transformerに互換性のあるVAEおよびテキストエンコーダーを組み合わせる。

## 実行条件

- READMEではモデル実行環境をLinux上のCUDA GPUとしている。チェックポイント、VAE、テキストエンコーダー等の取得が必要。標準推論はBase ARモデルとmulti-step Euler samplerを使う。DMDのfew-step推論には蒸留時と一致するBase ARモデルとDMD adapterの両方が必要で、adapter重みはREADME上で未公開。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Python 3.11のconda環境を作成し、ffmpegとrequirements.txtを導入する。`pip install -r requirements-download.txt`の後に`python download_models.py`でBase ARモデルと必要なVAE・テキスト部品を取得し、`python validate_data.py --manifest examples/selected/manifest.jsonl`で入力を検証する。標準推論は`torchrun --standalone --nproc_per_node=1 inference.py --manifest examples/selected/manifest.jsonl --model checkpoints/stateflow-ar --components checkpoints/components --output outputs/ar`で実行する。独自入力ではREADMEが示すcommon data formatに従ってmanifestを作成する。

## 変更履歴

- 2026-12-28: 初回登録
