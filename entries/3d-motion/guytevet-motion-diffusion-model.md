---
name: "Human Motion Diffusion Model (MDM)"
genre: "3d-motion"
url: "https://github.com/GuyTevet/motion-diffusion-model"
flags: ["unverified"]
risk_notes: "READMEの高速化率や精度に関する記述は著者の報告。独立した性能測定は未確認。"
repo: "GuyTevet/motion-diffusion-model"
stars: 4184
forks: 468
open_issues: 69
size_kb: 3536
language: "Python"
created: "2022-09-29"
updated: "2025-10-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134619830623891902"]
fetched_at: "2026-12-20T23:57:07.484432+00:00"
---

# Human Motion Diffusion Model (MDM)

## 出来ること

- PyTorchによる人体モーション生成の公式実装。Text to Motion、Action to Motion、Unconstrainedの学習・生成・評価を扱う。READMEには上半身編集と動作間の補間の追加も記載されている。

## 目的・背景

- ICLR 2023の論文「Human Motion Diffusion Model」の実装。著者は拡散ステップ数を1000から50に減らしたモデルと、CLIPの結果をキャッシュする改善を紹介している。

## 依存関係

- Python 3.7、conda3またはMiniconda3、CUDA対応GPU、ffmpeg。環境構築時にspaCyのen_core_web_smとOpenAI CLIPを導入する。生成方式に応じてSMPL関連ファイル、評価器、認識モデルなどを準備する。

## 実行条件

- READMEではUbuntu 18.04.5 LTSでテストしたと記載。Windows向けにはffmpegの導入先を案内しているが、全体の動作確認は記載されていない。テキスト生成のみの場合と、編集・学習・評価の場合で必要なデータが異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ffmpegを導入する。
2. リポジトリ直下で `conda env create -f environment.yml`、`conda activate mdm` を実行する。
3. `python -m spacy download en_core_web_sm` と `pip install git+https://github.com/openai/CLIP.git` を実行する。
4. Text to Motionの場合、`bash prepare/download_smpl_files.sh`、`bash prepare/download_glove.sh`、`bash prepare/download_t2m_evaluators.sh` を実行する。
5. READMEのHumanML3D手順に従ってデータを配置する。編集・学習・評価には完全なデータが必要。
6. 使用する事前学習モデルをREADMEのリンクから取得し、展開して `./save/` に配置する。添付READMEはモデル一覧の途中までのため、生成コマンドは確認できない。

## 変更履歴

- 2026-12-21: 初回登録
