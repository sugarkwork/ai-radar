---
name: "ViDecide"
genre: "video-gen"
url: "https://github.com/Kevin-thu/ViDecide"
repo: "Kevin-thu/ViDecide"
license: "unknown"
stars: 18
language: "Python"
created: "2026-11-19"
updated: "2026-11-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 23356
archived: false
flags: ["unverified"]
risk_notes: "成功率83.8%などの性能値はREADMEに記載された著者側の報告で、ここでは独立に検証していない。README末尾が途中で切れているため、評価条件の続きは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2125847026885881889"]
fetched_at: "2026-12-30T16:11:25.237437+00:00"
---

# ViDecide

## 出来ること

- Wan2.2-TI2V-5Bを使うSFT/CFT学習と推論、DiT-Bのスクラッチ学習、ベンチマークの厳密ルール検証、データ構築用スクリプトを含む。READMEは著者側の報告として、複数のゲーム・計画課題・ロボット計画ベンチマークで平均strict success rate 83.8%と記載している。

## 目的・背景

- 動画生成モデルが見た目の自然な動画を生成しても、論理的に正しい複数段階の判断を実行できるとは限らないという課題に対し、状態遷移を因果的に予測し、停止時点を判断する学習枠組みを提示する。READMEによるとCorrective Fine-tuning (CFT) は失敗した判断のノイズをモデル自身の成功継続へ対応づけ、policy-gradient最適化を使わずに修正する。これらの機能・効果と性能値はREADMEに記載された著者側の説明・報告であり、独立実測ではない。

## 依存関係

- READMEに記載の主な構成はPython 3.10、PyTorch 2.6、CUDA 12.6。`environment.yml` と `requirements.txt` を使用し、FlashAttention 2.7.4.post1は任意。RoboTwin-Plan verifierは別環境でPython 3.11と`requirements-verifier.txt`を使う。

## 実行条件

- READMEは動画1本の生成に約30 GB GPUメモリ、評価batch 8で約72 GBと記載。学習は複数GPUにモデルを分割し、2 GPU時のSFT stepで約65 GB、CFT stepで約80 GB/GPUのピークと説明している。モデル・データをHugging Faceから取得し、例では`run_example.sh`または`demo.py`を実行する。RoboTwin-Planの検証には別環境が必要で、新規エピソード描画にはRoboTwin 2.0が必要。数値と要件はいずれもREADME記載で、独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れ: リポジトリをcloneし、`conda env create -f environment.yml`で環境を作成。PyTorch/CUDA 12.6版と`requirements.txt`を導入し、`pip install -e .`およびCausal-Forcing setup scriptを実行する。Hugging Faceから必要な基盤モデル、ViDecideモデルとデータを取得後、`bash run_example.sh`でSokoban例を実行する。READMEの例では出力先は`outputs/demo/`。

## 変更履歴

- 2026-12-30: 初回登録
