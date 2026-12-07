---
name: "BlenRig"
genre: "3d-motion"
url: "https://github.com/jpbouza/BlenRig"
repo: "jpbouza/BlenRig"
license: "GPL-3.0"
stars: 195
language: "Python"
created: "2021-12-06"
updated: "2026-11-16"
forks: 17
open_issues: 8
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 400137
archived: false
flags: ["unverified"]
risk_notes: "README冒頭はBlenRig 6 BetaをBlender 5.0+向けとする一方、説明文はBlender 3.1+のファミリーと記載し、v5.0.0でBlender 5+対応、v4.0.0でBlender 3以前は非対応としている。対応バージョンの正確な範囲はREADME内で確定できない。実用・再現性は未確認。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:37:12.899083+00:00"
---

# BlenRig

## 出来ること

- 公式READMEでは、Blender向けにキャラクターの自動リギングとスキニングを行うシステムと説明されている。BlenRig armature、Mesh Deform cageとLattices、キャラクターの自動ウェイト付け用に既にリギングされたWeight Transfer Meshesを作成する。READMEの説明では現在の対応対象は二足歩行キャラクター。

## 目的・背景

- フィーチャーフィルム品質のリグ（高度な顔のシステムを含む）を作成することを目的とする、と公式READMEは説明している。これはREADME上の説明であり、独立した品質評価ではない。

## 依存関係

- READMEに明記された実行環境はBlender。追加の依存関係はREADMEで確認できない。

## 実行条件

- README冒頭にはBlenRig 6 (Beta) - Rigging System for Blender 5.0+と記載。一方、本文はBlender 3.1+のファミリー、更新履歴はv5.0.0でBlender 5+対応・v4.0.0でBlender 3以前非対応としているため、対応バージョンの範囲はREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: Object Add PanelのArmature Menuからリグを追加する。View3d Sidebar（Nキー）でBlenRig GUIを開き、Rigging AssistantのAutomated Rigging Guidesを開始してキャラクターをリギングする。実用・再現性は未確認。

## 変更履歴

- 2026-12-07: 初回登録
