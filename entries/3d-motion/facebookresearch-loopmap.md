---
name: "LoopMap"
genre: "3d-motion"
url: "https://github.com/facebookresearch/loopmap"
repo: "facebookresearch/loopmap"
license: "unknown"
flags: ["unverified"]
risk_notes: "投稿文にあるデモの動画入力、各パスの表示、再構成の書き出しは、添付READMEでは確認できません。READMEに記載されたGradioデモの案内と、投稿文の個別機能の主張を区別してください。 GitHub APIでライセンスを確認できていません。"
stars: 884
forks: 51
open_issues: 7
size_kb: 449012
language: "Python"
created: "2026-12-04"
updated: "2026-12-22"
archived: false
commits_30d: 22
commits_90d: 22
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130626015412334796"]
fetched_at: "2026-12-28T13:40:28.884799+00:00"
---

# LoopMap

## 出来ること

- 画像からカメラ姿勢、内部パラメータ、深度、点群を推定します。画像を一度エンコードし、潜在トークンを再利用して推定を反復改善します。反復回数を固定する方法と、潜在トークンの収束に応じて停止する方法があります。

## 目的・背景

- READMEでは、単一パスのフィードフォワード再構成モデルが推定を反復改善できず、難しい視点グラフで精度が落ちる課題に対し、VGGT-Ωの重みを再利用してテスト時に反復処理を加える方式として説明しています。精度向上の記述は著者側の説明であり、ここでは独立に検証していません。

## 依存関係

- Python 3.12とPyTorchを用意し、リポジトリを `python -m pip install .` でインストールします。Gradioアプリには `.[demo]` を追加します。

## 実行条件

- READMEにはNVIDIA CUDA（SM70以上）、AMD ROCm、Intel XPU、Apple Silicon（MPSおよびMLX）、CPUでの推論対応が記載されています。事前学習済み重みの取得にはFAIR Noncommercial Research Licenseへの同意とHugging Faceログインが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `micromamba create -n loopmap -c conda-forge python=3.12 -y` で環境を作り、有効化します。
2. 使用環境向けのPyTorchをインストールし、`python -m pip install .` を実行します。
3. Hugging Faceでライセンスに同意してログインし、`LoopMapper.from_pretrained("facebook/loopmap", device="cuda")` でモデルを読み込みます。
4. `load_images(...)` で画像を読み込み、`mapper.loop(images).primary` を実行します。結果には `camera_to_world`、`intrinsics`、`depth`、`points` が含まれます。

## 変更履歴

- 2026-12-28: 初回登録
