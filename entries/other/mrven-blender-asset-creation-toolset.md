---
name: "ACT: Game Asset Creation Toolset"
genre: "other"
url: "https://github.com/mrven/Blender-Asset-Creation-Toolset"
repo: "mrven/Blender-Asset-Creation-Toolset"
license: "GPL-3.0"
stars: 385
language: "Python"
created: "2019-06-03"
updated: "2026-07-29"
forks: 33
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 356284
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるOrigin Toolsの具体的な設定手順とGodotでの結果は、添付README本文では確認できず、再現性も未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Maxdkhye/status/2137521125093732642"]
fetched_at: "2026-12-28T22:39:59.353223+00:00"
---

# ACT: Game Asset Creation Toolset

## 出来ること

- READMEによると、Blender用のゲームアセット制作ツールセット。FBX/GLTFの一括エクスポート、原点調整、リネーム、UVツール、重複マテリアル整理などを含む。

## 目的・背景

- ゲーム向けアセット制作の作業を支援するアドオン。投稿者は静的道具の原点を揃えてGodotへ取り込む用途を紹介しているが、投稿中の実験結果は独立検証されていない。

## 依存関係

- 添付READMEには依存関係の記載なし。

## 実行条件

- README記載の配布版は、2025.2のBlender 4.2以降向け（Blender Extensions）、Blender 3.0以降向け（GitHub配布）、および旧版。投稿ではBlender 4.2以降で拡張管理から導入する手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者の手順では、静的道具を選択し、NパネルのACT → Origin ToolsでGeometry To Originをオフ、X/YをMiddle、ZをMinに設定。One-to-OneでGLTFを選び、Locationを有効にして個別GLBを書き出す。README本文ではこの具体的設定を確認できず、未検証。

## 変更履歴

- 2026-12-28: 初回登録
