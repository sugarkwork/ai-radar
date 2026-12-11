---
name: "Pixel Character Generator"
genre: "image-gen"
url: "https://github.com/AgaMiko/pixel_character_generator"
repo: "AgaMiko/pixel_character_generator"
license: "unknown"
stars: 154
language: "Jupyter Notebook"
created: "2020-04-28"
updated: "2026-11-03"
forks: 14
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 21257
archived: false
flags: ["unverified"]
risk_notes: "READMEでは2020年のプロジェクトで、2026年の更新は図、README、requirements.txt、ノートブックの一部修正に限られ、データセットとモデルは変更されていないと説明されています。実際の再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121286974644654246"]
fetched_at: "2026-12-11T23:16:57.134539+00:00"
---

# Pixel Character Generator

## 出来ること

- 64×64ピクセルキャラクターのデータセットTinyHero（3648枚、4方向）と、DCGAN、方向条件付きDCGAN、畳み込みオートエンコーダー、GANとオートエンコーダーを組み合わせたモデルを扱うノートブックを提供。READMEでは、条件付きDCGANが指定方向のキャラクターを生成し、組み合わせモデルが生成画像のノイズやアーティファクトの一部を除去すると説明しています。

## 目的・背景

- レトロゲーム風キャラクター画像でGANとオートエンコーダーを扱うプロジェクト。READMEによると、TinyHeroはUniversal LPC spritesheetをもとに作成され、性別、体型、肌色、装備にばらつきがあり、各キャラクターを4方向から収録しています。

## 依存関係

- ローカル実行ではREADME記載の手順としてrequirements.txtから依存関係をインストールします。データセット作成用ノートブック1にはGoogle Chromeと対応するchromedriverが必要です。

## 実行条件

- モデル用ノートブック3〜6はGoogle ColabとGPUを想定。ローカル実行では依存関係をインストールし、data.zipを展開してJupyter Notebookを起動し、各ノートブックのgoogle.colabアップロードセルを飛ばす手順がREADMEに記載されています。ノートブック1で新しいデータセットを作る場合はChromeとchromedriverを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: モデル用ノートブックをColabで開き、アップロードセルでリポジトリのdata.zipを選択して展開し、残りのセルを実行します。ローカルでは「pip install -r requirements.txt」「cd notebooks」「unzip ../data.zip」「jupyter notebook」を実行し、アップロードセルを飛ばします。

## 変更履歴

- 2026-12-11: 初回登録
