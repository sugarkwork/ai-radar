---
name: "Neural Motion Path (NMP)"
genre: "3d-motion"
url: "https://github.com/keasyone/NMP"
repo: "keasyone/NMP"
license: "MIT"
stars: 2
language: "unknown"
created: "2026-05-27"
updated: "2026-05-27"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 129
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、コードはMITライセンス、事前学習済み重みはLaFAN1（CC BY-NC-ND 4.0）で学習され非商用研究用途を想定と記載。重みの個別の利用規約や配布条件はこのREADMEだけでは確認できない。約58 fps、編集から応答まで0.016秒という値はREADME記載であり、独立実測ではない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133170278196728308"]
fetched_at: "2026-12-25T22:04:55.693301+00:00"
---

# Neural Motion Path (NMP)

## 出来ること

- 3D関節軌道（motion paths）を操作し、回転を直接指定せずに全身のポーズ列を生成する。READMEによると、Motion Generatorがポーズを合成し、Constraint Imposerが指定した手足などのエンドエフェクターに補正を適用する。README記載の実行環境はRTX 3070とi5-13600KFで約58 fps、編集からフィードバックまで0.016秒。これらの性能値は作者による記載で、独立実測ではない。

## 目的・背景

- モーションパスを編集して、事前レンダリング用キャラクターアニメーションの全身動作を作成・修正するシステム。READMEでは、ユーザーが編集したパスからポーズを推定し、エンドエフェクターの制約を適用すると説明している。

## 依存関係

- README記載の導入要件はPython 3.10、PyTorch 2.9.1、CUDA 12.8。主な記載パッケージはNumPy、PyYAML、tqdm、matplotlib、Open3D。

## 実行条件

- READMEの推論手順では、事前学習済み重みと設定ファイルを `demo/data/pretrained/` に置き、BVHをJSONに変換してから `python demo/open3d_viewer.py` を実行する。サンプルBVHと変換済みJSONがリポジトリに含まれるとREADMEに記載。重みは別途Google Driveから取得する手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、環境を有効化して `python demo/open3d_viewer.py` を実行する。事前にPython 3.10、PyTorch 2.9.1、CUDA 12.8の環境と `demo/data/pretrained/` の事前学習済み重みが必要。学習する場合はLaFAN1のBVHを指定ディレクトリに配置し、`python data_loaders/preprocessing.py` の後、`python training/train.py` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
