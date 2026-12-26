---
name: "HairMesh"
genre: "3d-motion"
url: "https://github.com/riel-gab/hairmesh"
repo: "riel-gab/hairmesh"
license: "GPL-3.0"
language: "Python"
created: "2026-11-08"
updated: "2026-12-05"
forks: 24
open_issues: 4
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 15201
archived: false
stars: 323
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2123793496381485245"]
fetched_at: "2026-12-26T02:33:20.717206+00:00"
---

# HairMesh

## 出来ること

- Blender上で頭部メッシュにカーブを描き、隣り合うカーブ間に壁を作ってヘアロックを形成できます。ロックをクアッドメッシュに変換した後もカーブを編集して再変換でき、変更されたメッシュだけを再構築するとREADMEは説明しています。ガイド、クラウン、接合、対称化や複数のモディファイアも利用できます。

## 目的・背景

- Stylized HairMesh CreatorをBlenderへ移植したプロジェクトです。READMEでは、元の手法とアプリケーションはcataracktaによるもので、作者の許可を得て移植したと説明しています。

## 依存関係

- Blender 5.1以降が必要です。

## 実行条件

- README記載の現行バージョンは1.2.0です。BlenderのPreferencesからGet Extensionsを開き、配布ZIPをInstall from Diskでインストールします。基本操作は、頭部メッシュを選択してObject ModeでShift+Alt+Hを押し、新規プロジェクトを作成し、カーブを2本描いて選択後に壁を作成、ConvertしてConfirmする流れです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 頭部メッシュを選択し、Object ModeでShift+Alt+Hを押してHairMeshを有効化し、新規プロジェクトを作ります。
2. Dでメニューを開き、グループを作成してDrawで頭部上にカーブを2本描きます。
3. 2本のカーブを選択し、Shift+右クリックからWalls / Lock > Create Wallを選びます。
4. Convert、Confirmの順に操作してメッシュへ変換します。

## 変更履歴

- 2026-12-26: 初回登録
