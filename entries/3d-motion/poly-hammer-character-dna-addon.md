---
name: "Character DNA Addon"
genre: "3d-motion"
url: "https://github.com/poly-hammer/character-dna-addon"
repo: "poly-hammer/character-dna-addon"
license: "GPL-3.0"
stars: 347
language: "Python"
created: "2024-12-09"
updated: "2026-12-21"
forks: 58
open_issues: 25
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 37
size_kb: 237667
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載の対応環境はBlender 5.2/5.3（Windows x64、Linux x64、macOS arm64）およびUnreal Engine 5.6〜5.9で作成されたMetaHuman .dnaファイル。投稿文の「Unrealプロジェクトへ変更を戻す」はREADMEにも記載があるが、個別環境での動作は未検証。Pro版の価格・詳細な利用条件はこのREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130588264025518181"]
fetched_at: "2026-12-28T17:47:19.775255+00:00"
---

# Character DNA Addon

## 出来ること

- MetaHumanの.dnaファイルをBlenderにインポートし、編集後にDNA経由でUnrealプロジェクトへ変更を戻せるとREADMEに記載。OpenRigLogicによるMetaHumanの頭部・身体コンポーネント評価に対応し、MetaHuman Animatorなどでリグ上の顔アニメーションを駆動できると説明されている。無料ベース版は.dnaのインポート・エクスポートに対応。高度なDNAエディターはPro版に含まれる。

## 目的・背景

- MetaHumanをBlenderでカスタマイズするためのアドオン。READMEは、BlenderとUnreal Engine間でMetaHuman DNAを通じて変更を扱う用途を説明している。

## 依存関係

- OpenRigLogic（DNAおよびRigLogicライブラリ）、Sentry SDK for Python、ufbx for Pythonを同梱するとREADMEに記載。

## 実行条件

- README記載の対応Blenderは5.2および5.3。Windows x64、Linux x64、macOS arm64に対応。MetaHuman CreatorでUnreal Engine 5.6、5.7、5.8、5.9を使って作成された.dnaファイルに対応すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEによると、Poly Hammerのアカウントを作成し、Extension Serverから無料ベース版をインストールする。Blenderで対応するMetaHuman .dnaをインポートして編集し、エクスポートしたDNAを使ってUnrealプロジェクトへ変更を戻す。

## 変更履歴

- 2026-12-28: 初回登録
