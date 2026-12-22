---
name: "Practical-RIFE"
genre: "video-gen"
url: "https://github.com/hzwer/Practical-RIFE"
repo: "hzwer/Practical-RIFE"
stars: 1083
forks: 142
open_issues: 9
size_kb: 3098
language: "Python"
created: "2021-06-16"
updated: "2026-08-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:54:13.462148+00:00"
---

# Practical-RIFE

## 出来ること

- 動画または連番PNGから補間フレームを生成する。READMEには補間倍率、出力FPS、出力形式、スケールなどの指定方法がある。作者は2024年8月時点で、4.24以降が一部の拡散モデル生成動画の後処理に適すると記載している。これは作者の説明で、独立した効果検証ではない。

## 目的・背景

- READMEによると、RIFEとSAFAを基に、実用性を高める機能や新しいモデルを取り入れることを目的とする。READMEは一般ユーザー向けにはSVFI、RIFE-App、FlowFramesを推奨し、このプロジェクトの対象をエンジニアや開発者としている。

## 依存関係

- READMEに掲載された依存関係ファイルを使ってpipで導入する。具体的なパッケージ一覧はここでは確認していない。

## 実行条件

- README記載の条件はPython 3.11以下。学習済みモデルを別途取得し、*.pyとflownet.pklをtrain_log/に置く手順が示されている。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone git@github.com:hzwer/Practical-RIFE.git`、`cd Practical-RIFE`、`pip3 install -r requirements.txt`。モデル一覧からモデルを取得してtrain_log/に配置後、動画は `python3 inference_video.py --multi=2 --video=video.mp4` で処理する。4倍補間は `--multi=4`。

## 変更履歴

- 2026-12-22: 初回登録
