---
name: "HY Motion Studio"
genre: "3d-motion"
url: "https://github.com/wa-ys/HY-Motion-Pipeline"
flags: ["unverified"]
risk_notes: "READMEによると、HY-Motion 1.0のライセンスはEU・英国・韓国を対象地域から除外し、GVHMRおよびSMPL-Xは非商用・研究利用のみです。モデルごとの原ライセンス確認が必要です。"
repo: "wa-ys/HY-Motion-Pipeline"
stars: 9
forks: 1
open_issues: 0
size_kb: 2931
language: "Python"
created: "2026-09-23"
updated: "2026-09-23"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135888195489591703"]
fetched_at: "2026-12-24T11:43:43.213309+00:00"
---

# HY Motion Studio

## 出来ること

- 文章からのモーション生成、動画からのモーションキャプチャ、FBXキャラクターへのリターゲット、手のポーズ指定、2キャラクターの配置、Blender・Cascadeur・Unity向けの受け渡し機能をREADMEが説明しています。動画入力は全身が映った1人の映像を対象とする記載です。これらはREADMEに記載された機能で、独立した動作検証は確認していません。

## 目的・背景

- 自分のPC上で文章や動画からキャラクターアニメーションを作成し、Blenderでキャラクターに適用して確認・書き出しするWindowsデスクトップアプリとして説明されています。

## 依存関係

- READMEの導入手順ではComfyUI、ComfyUI-HY-Motion1ノード、HY-Motion関連モデル、Blenderを使用します。動画からのモーションキャプチャにはComfyUI-MotionCaptureとSMPL-Xモデルが必要です。Cascadeur連携は任意です。

## 実行条件

- README記載ではWindows 10または11（64-bit）専用で、Blender 4.2以降が必要です。NVIDIA GPU・VRAM 16 GBを推奨し、モデルを含め約20 GBのディスク容量を目安としています。ソースから起動する場合はPython 3.11が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、ComfyUI portable版を用意して一度起動確認し、ComfyUI-HY-Motion1ノードと依存パッケージを導入します。続けて必要モデルを配置し、Blender 4.2以降をインストールします。HY Motion StudioはGitHub ReleasesのWindows ZIPを展開して起動するか、ソース版をPython 3.11環境で起動します。初回起動時にPreferencesでComfyUI、Python、Blender、キャラクターFBXの場所を確認します。

## 変更履歴

- 2026-12-24: 初回登録
