---
name: "SkinReady Lite"
genre: "other"
url: "https://github.com/mendbox/skinready-lite"
repo: "mendbox/skinready-lite"
stars: 4
forks: 0
open_issues: 0
size_kb: 11104
language: "Python"
created: "2026-11-29"
updated: "2026-12-05"
archived: false
license: "GPL-3.0"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133812004536340687"]
fetched_at: "2026-12-24T07:04:19.366886+00:00"
---

# SkinReady Lite

## 出来ること

- キャラクターメッシュとアーマチュアを指定してAuto Skinを実行し、頂点にスキンウェイトを設定する。READMEによると、頂点あたり最大4ボーンで、各頂点のウェイト合計は1。複数メッシュにも対応し、身体に近い衣服には下の身体のウェイトを割り当て、ボタン等の小さな部品は一体として動かす。1回の実行で合計15,000頂点まで。

## 目的・背景

- READMEは、穴、重なったシェル、分離したパーツ、非多様体形状などでBlenderのBone Heat自動ウェイトが失敗する場合に、ソリッドなボクセル版の形状上でウェイトを解くと説明している。効果の記述はリポジトリ作者によるもので、独立した実測ではない。

## 依存関係

- READMEではPure Pythonとnumpyを使用し、コンパイル済み部分はないとしている。

## 実行条件

- Blender 4.2以降（4.2 LTS、4.5 LTS、5.xを含む）。Windows、macOS、Linux対応。READMEではオフラインで動作し、インターネット、AIサービス、他のソフトウェアは不要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからskinready_lite-1.0.3.zipをダウンロードし、解凍せずBlenderのPreferences > Get Extensions > Install from Diskからインストールする。2. 3D ViewportでNキーを押し、SkinReady Liteタブを開く。3. Object Modeでキャラクターメッシュを選び、Armature欄でアーマチュアを指定する（メッシュと一緒に選択してもよい）。4. Auto Skinを実行する。Pose Modeでボーンを動かして結果を確認でき、Ctrl+Zで旧ウェイトに戻せる。

## 変更履歴

- 2026-12-24: 初回登録
