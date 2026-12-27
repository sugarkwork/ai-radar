---
name: "Effigy"
genre: "3d-motion"
url: "https://github.com/SifuInTheShell/Effigy"
repo: "SifuInTheShell/Effigy"
license: "MIT"
stars: 382
language: "Python"
created: "2026-10-14"
updated: "2026-12-27"
forks: 38
open_issues: 3
commits_30d: 41
commit_cadence: "daily"
commits_90d: 100
size_kb: 54124
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能、対応GPU、オフライン動作、商用利用に関する記述はプロジェクト作者の説明であり、独立検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131266552712589680"]
fetched_at: "2026-12-27T20:22:31.294920+00:00"
---

# Effigy

## 出来ること

- READMEでは、画像や文章からの3Dアセット生成、メッシュ修復・減面・リトポロジー、UV展開とPBRマップのベイク、テクスチャ編集、リグ・スキニング・アニメーション、ゲームエンジン等への書き出しを案内。FBX、glTF/GLB、OBJ、USD、STL、PLYの読み込みや、Godot・Unreal・Unity向けの出力も記載されている。各工程で新しいバージョンを作り、既存ファイルを上書きしない設計、MCP経由でエージェントからワークフローを利用する設計もREADMEに記載。これらは作者による機能説明で、独立検証済みの結果を示すものではない。

## 目的・背景

- 作者は、AI生成3Dアセットの工程をローカルで追跡・編集・自動化できるワークフローとして説明している。READMEでは生成、処理、再実行、バージョン管理を一つのアプリにまとめる目的が示されている。

## 依存関係

- README記載の構成要素にはTRELLIS.2、Pixal3D、SkinTokens、NVIDIA Kimodo、Blenderが含まれる。モデルやツールの具体的な組み合わせは機能により異なる。

## 実行条件

- READMEはWindows 11、Python 3.12、Blender 5.2.2 LTSを掲げ、NVIDIA 16 GB GPUを基本条件として示す。またAMD RX 9070のFast engine対応にも言及する。作者はインストール後にローカル・オフラインで動作すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからSETUP.md、MANUAL.md、各種how-toへの案内がある。README単体にはセットアップの具体的なコマンド列が含まれていないため、ここでは導入手順を補わない。

## 変更履歴

- 2026-12-27: 初回登録
