---
name: "Scenario for Unity"
genre: "3d-motion"
url: "https://github.com/scenario-labs/unity-plugin"
repo: "scenario-labs/unity-plugin"
license: "MIT"
stars: 92
language: "C#"
created: "2023-06-19"
updated: "2026-12-27"
forks: 6
open_issues: 12
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 9
size_kb: 49241
archived: false
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2137511387664453642"]
fetched_at: "2026-12-29T04:06:03.517476+00:00"
---

# Scenario for Unity

## 出来ること

- READMEでは、Unity Editor内で画像、動画、3Dモデル、キャラクターアニメーション、音声、PBR素材、スカイボックスを扱うと説明しています。3Dモデルにはプロンプトによる編集、リテクスチャ、リメッシュ、リギング、アニメーション、パーツ分割を行え、結果をUnityアセットとして取り込むとしています。

## 目的・背景

- Scenarioの生成機能をUnity Editorから利用し、生成物をPrefab、Material、Animator ControllerなどのUnityアセットとしてプロジェクトへ取り込むためのプラグインです。READMEには、Unity内で生成から3D素材の編集・アニメーションまで行う構成が記載されています。

## 依存関係

- READMEの導入手順では、パッケージがglTFast（UnityのGLB importer）とNewtonsoft JSONを取り込むとしています。

## 実行条件

- Unity 6.0以降が必要です。READMEではUnity 6.3、macOS、URPおよびBuilt-in pipelineでテストしたと記載しています。Editor専用で、player buildにはパッケージの内容を含めないとしています。ScenarioへのサインインまたはAPI keyが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「Install package from git URL」を選び、`https://github.com/scenario-labs/unity-plugin.git?path=/Packages/com.scenario.unity`を指定します。インストール後、「Window > Scenario」（Alt+Shift+S）を開きます。READMEにはリリースのtarballから導入する手順もあります。

## 変更履歴

- 2026-12-29: 初回登録
