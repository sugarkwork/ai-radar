---
name: "Yan-K Avatar Toolbox"
genre: "3d-motion"
url: "https://github.com/Yan-K/AvatarToolbox"
repo: "Yan-K/AvatarToolbox"
license: "MIT"
stars: 96
language: "C#"
created: "2024-11-27"
updated: "2026-12-23"
forks: 13
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20455
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/nagi_aiwatch/status/2135742848054297032"]
fetched_at: "2026-12-24T07:01:10.437285+00:00"
---

# Yan-K Avatar Toolbox

## 出来ること

- Unityエディター内でVRChatアバターを操作するツール群。Pose EditorはIK/FKによるポーズ編集とアニメーションクリップ保存、Material Converterは各種シェーダー間のマテリアル変換、Physics Converterはボーン物理とConstraintの変換に対応する。Blendshape Editorで複数のBlendshapeを編集し、アニメーションクリップとして入出力できる。Material Editor、プレビュー用Scene Controller、unitypackageのSmart Packageも含む。

## 目的・背景

- アバターのポーズ、マテリアル、物理設定、Blendshapeやプレビュー環境をUnity上で編集・管理するためのエディターツール。

## 依存関係

- 公式READMEではUnity 2022.3以降が必要とされている。VRChat SDKは不要。Scene Controllerのポストプロセッシング機能では、Unity Post Processingパッケージがない場合にウィンドウからインストールできると記載されている。

## 実行条件

- Unity 2022.3以降のプロジェクトに導入して使用する。VCC/ALCOM、Booth、GitHub Releasesの.unitypackage、またはUnity Package ManagerからGit URLで導入できる。ツールはTools/Yan-Kメニューにあり、英語、中国語（簡体字・繁体字）、日本語、韓国語で利用可能とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入方法のいずれかでUnity 2022.3以降のプロジェクトに追加し、UnityのTools/Yan-Kメニューから目的のツールを開く。Package ManagerでGit URLを使う場合は `https://github.com/Yan-K/AvatarToolbox.git?path=/Packages/com.yank.avatartoolbox` を指定する。

## 変更履歴

- 2026-12-24: 初回登録
