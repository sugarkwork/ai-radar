---
name: "OpenVibeModel"
genre: "3d-motion"
url: "https://github.com/Somiona/OpenVibeModel"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の11技能に対しREADMEは19技能と記載。 元投稿は11技能と記載。添付READMEは19技能と明記しているため19を採用。掲載内容は作者の説明に基づき、実用・再現性は未検証。コード・技能はMIT、作例はCC BY-NC-SA 4.0。"
repo: "Somiona/OpenVibeModel"
stars: 162
forks: 7
open_issues: 0
size_kb: 7246
language: "Python"
created: "2026-12-14"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 32
commits_90d: 32
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133887501127291170"]
fetched_at: "2026-12-23T11:48:35.035358+00:00"
---

# OpenVibeModel

## 出来ること

- Blenderのネイティブ形状編集を Coding Agent と組み合わせ、キャラクターの造形、局所修正、四辺面トポロジー、服装、リグ、審美・技術の二軌道レビューを進める技能集。READMEはメッシュ検査とポーズ監査のスクリプトを紹介している。

## 目的・背景

- 作者は前台の.blendを編集可能な作業現場として維持し、局所修正と撤回、多角度レビューを行う制作手順を提示している。Snow作例は方法の展示用で、新キャラクターの底モデルとしては提供されていない。

## 依存関係

- 基本構成はローカルBlenderとCoding Agent。技能の一括導入にはnpxを使用。推奨の双MCP連携ではuvxとBlender用の公式・コミュニティ拡張を使用する。技能のオフライン書き出しはPython 3.9以上の標準ライブラリのみとREADMEに記載。

## 実行条件

- Blender 5.1以上を推奨。READMEによれば公式MCPはBlender 5.1以上、コミュニティMCPは3.0以上。Windows PowerShell 5.1ではnpx.cmdを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderをインストールし、blender --versionで確認する。
2. npx skills add Somiona/OpenVibeModel を実行する。Windowsでは npx.cmd skills add Somiona/OpenVibeModel を使用できる。
3. 参考画像または既存.blendを用意し、Agentにovm-coreで環境確認とモデル編集、審美・技術レビューを依頼する。
4. MCPを利用する場合はREADMEのenvironment-and-mcp.mdに従って設定する。

## 変更履歴

- 2026-12-23: 初回登録
