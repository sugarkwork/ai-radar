---
name: "Pelican Cyclist"
genre: "3d-motion"
url: "https://github.com/metazero-dev/pelican-cyclist"
repo: "metazero-dev/pelican-cyclist"
stars: 1
forks: 0
open_issues: 0
size_kb: 17063
language: "unknown"
created: "2026-12-09"
updated: "2026-12-09"
archived: false
license: "CC0-1.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135314403591434686"]
fetched_at: "2026-12-22T13:26:03.643568+00:00"
---

# Pelican Cyclist

## 出来ること

- READMEによると、ペリカンと自転車のGLB・Blenderファイルを収録。17個の名前付きピボットで操舵、胴体の傾き、翼などを制御できる。Ride、Idle、Glide、Honkの4ループを30 FPSで収録し、Rideでは脚のIKで足をペダルに固定すると説明されている。実ファイルの動作は未検証。

## 目的・背景

- ゲームやWebの3Dシーン、独自アニメーションの素材として利用するためのCC0 1.0 3Dアセット。READMEではテクスチャを両形式に内包し、個人・商用利用に対応するとしている。

## 依存関係

- Blenderで編集する場合はBlenderを使用。READMEのソースファイルはBlender 5.2。Three.jsの例ではthreeとGLTFLoaderを使用する。テクスチャは同梱と記載されている。

## 実行条件

- GLBはglTF 2.0形式。Blender版はZ上向き・−Y前方、glTF版はY上向き・+Z前方。対応OSや最低対応バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blenderでpelican-cyclist.blendを開き、SpaceでRideを再生する。NLAエディターで各トラックを切り替える。Three.jsではGLTFLoaderでGLBを読み込み、AnimationMixerでRideを再生し、描画ループでmixer.update(deltaSeconds)を呼ぶ。

## 変更履歴

- 2026-12-22: 初回登録
