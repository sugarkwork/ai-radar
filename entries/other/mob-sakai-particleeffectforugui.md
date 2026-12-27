---
name: "Particle Effect For UGUI (UI Particle)"
genre: "other"
url: "https://github.com/mob-sakai/ParticleEffectForUGUI"
repo: "mob-sakai/ParticleEffectForUGUI"
license: "MIT"
stars: 6064
language: "C#"
created: "2018-06-22"
updated: "2026-12-02"
forks: 767
open_issues: 37
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 14
size_kb: 24592
archived: false
flags: ["unverified"]
risk_notes: "READMEの概要バッジはUnity 2018.2+、Installation節はUnity 2018.3以降としており、最低対応バージョンの記載に食い違いがあります。README記載の機能・性能は作者の説明で、独立した実機検証は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/songsong/status/2131947058588459045"]
fetched_at: "2026-12-27T06:00:33.286237+00:00"
---

# Particle Effect For UGUI (UI Particle)

## 出来ること

- UnityのParticleSystemをCanvasRendererでUIに表示し、UI要素との並べ替えやMask／RectMask2Dによるマスクに対応するとREADMEは説明しています。追加のCamera、RenderTexture、Canvasを必要としない構成です。

## 目的・背景

- UI上のパーティクル表示にMeshBake／MeshTrailBake APIを使い、ParticleSystemをCanvasRenderer経由で描画するパッケージです。

## 依存関係

- READMEにはUnity Package ManagerまたはOpenUPMを使う導入方法が記載されています。

## 実行条件

- READMEのInstallation節ではUnity 2018.3以降が必要とされています。URP／HDRP対応もREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unity Package Managerで「Window > Package Manager」から「+ > Add package from git URL...」を選び、`https://github.com/mob-sakai/ParticleEffectForUGUI.git`を入力して追加します。READMEにはOpenUPM CLIで`openupm add com.coffee.ui-particle`を実行する方法もあります。

## 変更履歴

- 2026-12-27: 初回登録
