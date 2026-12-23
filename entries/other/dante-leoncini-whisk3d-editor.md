---
name: "Whisk3D"
genre: "other"
url: "https://github.com/Dante-Leoncini/Whisk3D-Editor"
repo: "Dante-Leoncini/Whisk3D-Editor"
flags: ["unverified"]
risk_notes: "READMEはpre-alphaと説明しています。機能・対応環境・実行条件はREADME上の作者の説明であり、各環境での実用性や再現性は独立確認していません。"
stars: 342
forks: 23
open_issues: 2
size_kb: 499809
language: "C++"
created: "2024-08-30"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 23
commits_90d: 87
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122925267257565442"]
fetched_at: "2026-12-23T14:41:54.753772+00:00"
---

# Whisk3D

## 出来ること

- 公式READMEによると、ローポリ志向の2D/3D制作ツールで、モデリング、リギング・アニメーション、テクスチャ編集、レンダリングに対応します。ゲーム制作機能としてLuaスクリプト用エディタ、物理、パーティクル、2D UIエディタ、サウンドなどを挙げています。これらはREADMEに記載された機能説明です。

## 目的・背景

- 作者は、古い端末でも3D制作やゲーム開発を可能にし、ハードウェアの寿命を延ばすことを目指すと説明しています。READMEではプロジェクトをpre-alphaとしています。

## 依存関係

- READMEにある情報だけでは、開発・ビルド時の依存関係を特定できません。

## 実行条件

- README記載の条件は、Windows・GNU/Linux・macOSではOpenGL 1.x対応GPU、AndroidではAndroid 2.3/API 10以降、WebではWebGL対応ブラウザです。Symbian、Dreamcast、Nintendo 3DSにも言及があり、Dreamcastと3DSは実験的対応と説明されています。Vulkan利用やGPUレイトレーシングには対応するVulkan環境が必要とされています。いずれもREADME上の作者の説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、各OS向けの手順を `platform/<system>/README.md` に案内しています。共通の最初の手順として `git submodule update --init --recursive` を記載し、各プラットフォームのビルドスクリプトもこの処理を行うと説明しています。READMEに案内された手順の記録であり、実行確認はしていません。

## 変更履歴

- 2026-12-23: 初回登録
