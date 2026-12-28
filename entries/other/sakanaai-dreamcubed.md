---
name: "Dream-Cubed"
genre: "other"
url: "https://github.com/SakanaAI/DreamCubed"
repo: "SakanaAI/DreamCubed"
license: "Apache-2.0"
stars: 87
language: "Python"
created: "2026-04-14"
updated: "2026-11-14"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 43769
archived: false
flags: ["unverified"]
risk_notes: "生成品質、実用性、再現性は独立に確認していません。READMEにある性能や機能の説明は、リポジトリ作者の記述として扱っています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131003499714617729"]
fetched_at: "2026-12-28T01:50:04.862220+00:00"
---

# Dream-Cubed

## 出来ること

- READMEによると、Minecraftのボクセルデータを扱うMD4、連続表現のDDPM、自己回帰ベースラインの学習・評価コードを含みます。推論用には、標準インペインティング、バイオーム差し替え、シードコンテキストからのインペインティングの手順が掲載されています。

## 目的・背景

- Minecraftの地形・マップ由来データを使うDream-Cubedの学習、推論、評価を行うためのリポジトリです。READMEは、自然生成ワールド由来と人手制作マップ由来のデータセットおよび事前学習済みモデルへのリンクを案内しています。

## 依存関係

- READMEのセットアップ例はPython 3.10、CUDA対応のPyTorch 2.5.1とtorchvision 0.20.1、requirements.txtを使用します。例示されたCUDA wheelには対応するNVIDIAドライバーが必要とされています。データスクレイピング用ユーティリティには別のrequirements.txtがあります。

## 実行条件

- リポジトリのルートから実行し、Pythonの分離環境を使う手順です。READMEはモデルとバッチサイズに十分なメモリを持つハードウェアを求めています。例示構成はCUDA 12.1向けで、複数GPUではAccelerateを使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 標準インペインティングは、チェックポイント、マッピングファイル、generated_samples形式の入力フォルダーを用意し、`python inpaint.py --checkpoint path/to/model_best.pt --mappings path/to/mappings.pt --source_folder path/to/generated_samples --experiment_mode standard --num_variants 4` を実行します。READMEでは標準プロトコルの入力を32³チャンク、保持するコンテキストを8×32×8の角領域と説明しています。

## 変更履歴

- 2026-12-28: 初回登録
