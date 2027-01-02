---
name: "BlendToys"
genre: "3d-motion"
url: "https://github.com/Laconleth/blendtoys"
repo: "Laconleth/blendtoys"
license: "GPL-3.0"
stars: 11
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 4048
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2138797855012008172"]
fetched_at: "2027-01-02T03:22:45.652149+00:00"
---

# BlendToys

## 出来ること

- READMEでは、Merge Toolが頂点の結合、詳細形状に応じた距離調整、法線修正、重複面除去、元のシェーディング情報からの鋭角エッジ判定を行うと説明されている。Selection Toolは構造が似た部品の選択と、部品内部に隠れた面の選択に対応するとされる。

## 目的・背景

- 作者は、モデルの頂点を通常の方法で結合するとシェーディングが崩れたり細部が失われたりする問題に対処するためのBlenderモデリングツールとして説明している。READMEには、以前の結合で失われた詳細は復元できないとの制限も記載されている。

## 依存関係

- READMEに外部依存関係の記載はない。

## 実行条件

- Blender 4.1以降向け。READMEではBlender 5.0および5.3.1でテストしたと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの最新リリースからblendtoys.zipを取得し、展開せずにBlenderのEdit > Preferences > Add-onsを開く。右上のメニューからInstall from Diskを選び、ZIPを指定してBlendToysを有効にする。Merge Toolは対象オブジェクトを事前に結合せず選択し、NパネルのBlendToysタブからMerge & Fixを実行する。内部面の選択は対象オブジェクトを編集モードにしてInterior Selectionを実行し、結果を確認してから削除する。

## 変更履歴

- 2027-01-02: 初回登録
