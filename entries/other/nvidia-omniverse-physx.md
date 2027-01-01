---
name: "NVIDIA PhysX"
genre: "other"
url: "https://github.com/NVIDIA-Omniverse/PhysX"
repo: "NVIDIA-Omniverse/PhysX"
license: "BSD-3-Clause"
stars: 4921
language: "C++"
created: "2022-10-04"
updated: "2026-12-29"
forks: 709
open_issues: 164
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 198228
archived: false
flags: ["unverified"]
risk_notes: "READMEにはトップレベルのBSD-3-Clause表記と、コンポーネント別の異なるライセンス条件が併記されています。READMEによるとphysx/とovphysx/のソースはApache-2.0（同梱コンポーネント例外あり）で、バイナリ・SDK・wheel等には別条件があります。利用対象に対応するライセンスファイルを確認してください。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/marfinxx/status/2138978667459993845"]
fetched_at: "2027-01-01T21:44:54.496683+00:00"
---

# NVIDIA PhysX

## 出来ること

- 公式READMEによると、リポジトリにはリアルタイム物理シミュレーションエンジンのPhysX SDK、USD物理シミュレーション向けC APIとPythonバインディングを備えるovphysx、破壊・破砕シミュレーション用Blast SDK、流体・火災シミュレーション用Flow SDKが含まれます。

## 目的・背景

- 物理シミュレーション機能を提供するSDK群です。投稿文ではNVIDIA PhysXをゲーム制作向けツール群の一つとして挙げていますが、AIエージェント連携やプロンプト実行の説明は添付READMEで確認できません。

## 依存関係

- READMEにあるovphysxの説明はUSD物理シミュレーションとDLPack tensor interopに言及しています。その他の依存関係は添付READMEから確認できません。

## 実行条件

- READMEはovphysx 0.8をPhysX SDK 5.13.0と対応付けています。SDK本体の詳細なビルド要件・対応OSは添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはovphysxについて `pip install ovphysx` と記載しています。SDK本体の導入・ビルド手順は添付READMEに含まれていません。

## 変更履歴

- 2027-01-01: 初回登録
