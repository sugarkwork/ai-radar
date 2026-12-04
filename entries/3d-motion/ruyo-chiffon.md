---
name: "Chiffon"
genre: "3d-motion"
url: "https://github.com/ruyo/Chiffon"
repo: "ruyo/Chiffon"
license: "MIT"
stars: 19
language: "C++"
created: "2026-11-30"
updated: "2026-11-30"
forks: 1
open_issues: 0
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 10766
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ruyo_h/status/2127564891854905372"]
fetched_at: "2026-12-01T06:35:58.137066+00:00"
---

# Chiffon

## 出来ること

- Unreal Engine上でGPUクロスシミュレーションを行い、スキンメッシュの服や髪を揺らす。固定する箇所と揺れる箇所を設定し、PhysicsAssetのカプセルや球との衝突も設定できる。READMEには手動設定とAIエージェントを利用する手順がある。

## 目的・背景

- Unreal Engineのキャラクターに、服や髪の揺れを設定するためのプラグイン。作者はAIコーディングエージェントを使って開発したと記載している。

## 依存関係

- VRM4Uは必須ではない。README記載のAIエージェント利用手順では、Epic公式Unreal Engine Skillとプロジェクト内のUnreal MCP、All Toolsetsを使う。

## 実行条件

- Unreal Engine 5.8以降が必要で、READMEでは5.8で確認したと記載。負荷参考値はGeForce RTX 4070 Ti、Core i7-13700K、Windows 11、Unreal Engine 5.8.4、D3D12での条件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象プロジェクトにプラグインを導入する。手動ではスケルタルメッシュを右クリックし、Create → Chiffon Clothから揺れの種類を選び、Range、Pin、Motion、Collisionを設定して保存する。AIエージェント利用手順ではMCPプラグインを有効化し、VRMファイルのインポートと揺れの設定を依頼する。

## 変更履歴

- 2026-12-04: 初回登録
