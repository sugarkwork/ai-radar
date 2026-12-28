---
name: "Roblox Low-Poly 3D Studio"
genre: "3d-motion"
url: "https://github.com/Eminolol/roblox-lowpoly-3d-studio"
repo: "Eminolol/roblox-lowpoly-3d-studio"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 10415
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行時間、VRAM要件、作例のポリゴン数やUGC適合性は作者の報告で、独立には検証していない。Hunyuan3D-2 WinPortableの導入には約3.3 GBのダウンロードが記載されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130663759236788630"]
fetched_at: "2026-12-28T11:48:39.214811+00:00"
---

# Roblox Low-Poly 3D Studio

## 出来ること

- 単一の2D参照画像から、パーツ分割・フラットカラーのRoblox Studio向けFBXを作るローカルパイプライン。READMEでは、Hunyuan3D-2mini-turboで形状を生成し、Blenderで浮遊片の除去、向きと接地位置の調整、studスケール化、パーツ分割、低ポリゴン化、FBX出力を行うと説明されている。ローカルWebパネルでは3D表示、ワイヤーフレーム表示、パーツごとの表示切り替え、parts.json編集、Luauパレット生成ができるとの記載。

## 目的・背景

- READMEは、テクスチャ生成を使わずパーツごとのフラットカラーにする理由として、必要VRAMを抑え、Roblox Studio内で色や素材を変更でき、UV seamを避けられることを挙げている。これらはREADMEに記された設計意図・作者の説明。

## 依存関係

- README記載の要件は、Python 3.10以降とPillow、Git、Roblox Studio、Blender 4.2以降。新規モデル生成にはHunyuan3D-2 WinPortableの導入が必要。

## 実行条件

- READMEではWindows 10/11を対象とし、BlenderスクリプトはmacOS/Linuxでも動作すると記載。Hunyuan3D-2 WinPortableはWindows専用。NVIDIA GPUのVRAM 8 GB以上（12 GB推奨）とシステムRAM 16〜32 GBが要件として示されている。作者はRTX 3060 12 GBとBlender 5.3で構築・テストしたと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてPillowを導入し、必要ならsetup_hy3d.ps1または案内された手動手順でHunyuan3D-2 WinPortableを用意する。Windowsではpanel/start_panel.batでパネルを起動し、参照画像、プリセット、パーツ設定を指定して生成・調整し、FBXをRoblox Studioへインポートする。付属の作例はHunyuan3D未導入でもパネルで確認できるとの記載。

## 変更履歴

- 2026-12-28: 初回登録
