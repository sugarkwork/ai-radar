---
name: "SkyReels V2"
genre: "video-gen"
url: "https://github.com/SkyworkAI/SkyReels-V2"
repo: "SkyworkAI/SkyReels-V2"
license: "unknown"
stars: 7890
language: "Python"
created: "2025-04-15"
updated: "2026-01-29"
forks: 1750
open_issues: 415
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10085
archived: false
flags: ["unverified"]
risk_notes: "READMEが示すテスト環境はPython 3.10.12。実行に必要なハードウェア条件や、ここに記載したコマンドの実機での再現性は未確認。ライセンスは取得済みリポジトリ情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:49:39.163452+00:00"
---

# SkyReels V2

## 出来ること

- 公式READMEによると、SkyReels V2は動画生成モデルの重みと推論コードを提供する。Diffusion Forcingモデルはテキストからの動画生成と画像からの動画生成に対応し、長尺動画生成向けの同期・非同期推論例が掲載されている。READMEの「SOTA performance」等は作者側の説明で、独立評価として確認したものではない。

## 目的・背景

- READMEは、AutoRegressive Diffusion-Forcingアーキテクチャを用いた動画生成モデルとして紹介している。

## 依存関係

- READMEの導入手順は、リポジトリをcloneし、`pip install -r requirements.txt`を実行するもの。依存パッケージの個別一覧はここで確認できたREADME内容には含まれていない。

## 実行条件

- READMEに記載されたテスト環境はPython 3.10.12。モデルのダウンロード先としてHugging FaceとModelScopeが案内されている。ハードウェア要件は確認できた内容に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`git clone https://github.com/SkyworkAI/SkyReels-V2`、`cd SkyReels-V2`、`pip install -r requirements.txt`を実行する。モデルをダウンロードし、生成コマンドの`--model_id`にモデルIDまたはモデルパスを指定する。READMEにはDiffusion Forcing 14B-540Pを使い、`python3 generate_video_df.py`へ解像度、フレーム数、プロンプト等を渡す同期生成例がある。実機での実行・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
