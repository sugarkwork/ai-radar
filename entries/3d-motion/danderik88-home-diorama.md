---
name: "Home Diorama"
genre: "3d-motion"
url: "https://github.com/danderik88/home-diorama"
repo: "danderik88/home-diorama"
license: "unknown"
stars: 31
language: "unknown"
created: "2026-10-31"
updated: "2026-11-01"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 45546
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず不明。READMEではカード自体は未公開と説明されており、掲載手順の実用性や再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132430418037051899"]
fetched_at: "2026-12-26T17:28:47.842289+00:00"
---

# Home Diorama

## 出来ること

- Blenderで住宅の俯瞰画像をあらかじめ作成し、Home Assistantの状態に応じて画像を重ねるダッシュボードを構成する手順を解説。READMEによると、昼の太陽位置別、夜、照明、開いたドアなどの画像を用意し、天候や動く要素をカード上に描画する。カード自体は公開されていない。

## 目的・背景

- 壁掛けタブレットで家の状態を建築模型風に表示するための制作ガイド。READMEはリアルタイム3Dではなく事前作成画像を使う方式と説明している。

## 依存関係

- READMEに挙げられているものはHome Assistant、Blenderを動かすコンピューター、Blender、AI、間取り図または寸法付きスケッチ、室内写真。任意でLiDAR対応iPhoneと3D Scanner App、素材としてPoly HavenやSketchfabのモデル、壁掛け表示用にHome AssistantアプリとHACSのkiosk-modeも記載されている。

## 実行条件

- READMEの例ではMac（Apple silicon）またはNVIDIA GPU搭載PCでBlenderを使い、画像一式の作成に1時間から数時間かかるとしている。例の表示端末はiPad Air 4。これらはREADME記載の例であり、他環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 部屋の輪郭、壁厚、ドア・窓、家具、照明を記述する`layout.json`を作る。2. 間取り図または寸法付きスケッチと各部屋の写真を用意し、家具や素材を整える。3. カメラ位置を固定してBlenderで昼夜・照明・ドア等の画像をレンダリングする。4. Home Assistantの状態に合わせて画像を選択・重ね、動く要素を表示するカードを構成する。READMEにはAIに作業させる手順と各段階の確認方法が記載されている。

## 変更履歴

- 2026-12-26: 初回登録
