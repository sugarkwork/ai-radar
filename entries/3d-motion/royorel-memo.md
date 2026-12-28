---
name: "MEMO"
genre: "3d-motion"
url: "https://github.com/royorel/MEMO"
repo: "royorel/MEMO"
stars: 22
forks: 4
open_issues: 1
size_kb: 13618
language: "C++"
created: "2026-11-20"
updated: "2026-11-26"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130928000485257429"]
fetched_at: "2026-12-28T03:50:06.951280+00:00"
---

# MEMO

## 出来ること

- 複数視点動画から動的シーンを再構成し、Gaussianから各フレームのwatertight meshを抽出します。`--all_frames`で全フレーム、`--evenly_spaced N`で等間隔のN時点、`--times`でフレーム間を含む任意の時刻を指定できます。これらはREADMEに記載された機能です。

## 目的・背景

- 動的シーンの再構成結果から時点ごとのメッシュを得る研究用プロジェクトです。READMEには論文、プロジェクトページ、Blender-Momentsデータセットへのリンクがあります。

## 依存関係

- README記載の導入手順ではconda環境を作成し、CUDA向けPyTorchとCUDA拡張を導入・ビルドします。動画スクリプトでBlenderを使うための`memo-blender`環境も作成されます。

## 実行条件

- READMEはLinux、NVIDIA GPU（メモリ40 GB以上を推奨）、`nvcc`がPATH上にあるCUDA Toolkit、gcc 11.0以上、condaを要件として記載しています。リリースのテスト環境としてRocky Linux 8.10、NVIDIA A100 80 GB、CUDA 12.9を挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのquickstartでは、`bash install.sh`で環境を作成して`conda activate memo`を実行し、`python -m scripts.download_models --out models --scenes elephant`でelephantモデルを取得します。その後、`python -m memo.render_video`で動画をレンダリングし、`python -m memo.extract_mesh`でメッシュを抽出します。READMEによれば、この例は画像のダウンロードや学習なしで実行できます。

## 変更履歴

- 2026-12-28: 初回登録
