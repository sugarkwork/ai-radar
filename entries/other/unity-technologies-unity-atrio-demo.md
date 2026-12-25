---
name: "Atrio"
genre: "other"
url: "https://github.com/Unity-Technologies/Unity-Atrio-Demo"
repo: "Unity-Technologies/Unity-Atrio-Demo"
license: "unknown"
stars: 30
language: "C#"
created: "2026-11-04"
updated: "2026-12-10"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 5459
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス情報はunknown。READMEにあるBuilding Blocksコンポーネントはearly previewで、名称・API・ワークフローが変更される可能性がある。README記載の機能説明は作者による説明であり、独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123665393638396222"]
fetched_at: "2026-12-25T11:30:02.384524+00:00"
---

# Atrio

## 出来ること

- READMEでは、Unity URPのSurface Cache Global Illumination（SCGI）、Screen Space Reflections（SSR）、Ground Truth Ambient Occlusion（GTAO）、Slope-Scale Depth Biasを使うサンプルシーンと説明されている。SCGI・SSR・GTAOはrendererとvolume profilesで個別に切り替えて比較でき、Slope-Scale Depth BiasはProject Settings > Graphics > URP > Depth Bias Modeに設定箇所がある。シーンには太陽を動かすOrrery、懐中電灯、インタラクション可能な猫なども含む。

## 目的・背景

- READMEによると、AtrioはUnite 2026の基調講演と東京の展示デモ向けに制作され、プロジェクトを開いて動かし、仕組みを調べられるよう公開された。

## 依存関係

- README記載の要件はUnity 6.7（6000.7.0f1 LTS以降）とUniversal Render Pipeline 17.7.0。Package Managerが初回起動時に依存パッケージを取得する。Building BlocksパッケージはリポジトリのPackagesフォルダに含まれる。

## 実行条件

- Unity Hubにプロジェクトフォルダを追加し、指定バージョンで開く。Assets/Scenes/Atrio.unityを開いてPlayを押す。READMEにはWindows、macOS、Linux、Android向けのBuild Profilesがあると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ版はUnity Hubでプロジェクトを開き、Assets/Scenes/Atrio.unityを開いてPlay。Asset Store版を自分のURPプロジェクトにインポートする場合は、シーンを開く前にTools > Atrio > Apply Project Settingsを一度実行し、その後Assets/Atrio/AtrioScenes/Atrio.unityを開いてPlayする。SCGIの変化を見る場合はOrreryで太陽を動かし、直射光が当たる場所と日陰の面に届く間接光を観察する。READMEではSCGI設定はbaking不要と説明されている。

## 変更履歴

- 2026-12-25: 初回登録
