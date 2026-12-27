---
name: "AHA-3D"
genre: "3d-motion"
url: "https://github.com/KevinXu02/aha-3d"
repo: "KevinXu02/aha-3d"
license: "Apache-2.0"
stars: 759
language: "Python"
created: "2026-09-23"
updated: "2026-12-27"
forks: 58
open_issues: 5
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 74796
archived: false
flags: ["unverified"]
risk_notes: "READMEの注意では、形状生成など一部の処理がCodexを `--sandbox danger-full-access` で実行し、作業ディレクトリ外のファイルにもアクセスできる。prepは再構成の検証前にモデル呼び出しやローカルコマンドを実行する場合がある。READMEは信頼できる入力とリポジトリのみを使うよう案内している。結果の正式な受け入れは保留で、品質状態と未解決の品質指摘は別途確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131275067065798889"]
fetched_at: "2026-12-27T19:50:41.325024+00:00"
---

# AHA-3D

## 出来ること

- 部屋の動画または写真から、家具・素材・照明を含む編集可能なBlenderシーンを作成する。生成結果はブラウザーで確認でき、ファーストパーソン視点のウォークスルーも構築できる。READMEでは、形状生成、外観処理、異常修復などの一部工程にCodexを使用すると説明している。

## 目的・背景

- 研究用途での利用時はAHA-3Dの引用を求めている。READMEは、現在の `1.1` ブランチと `v1.1` タグ、論文リリースの `v1.0` を区別している。

## 依存関係

- README記載のCLI手順では `pip install -e ".[pipeline]"` を実行する。LinuxまたはWSL2、Python 3.11以降、Blender 5.x、NVIDIA CUDA GPU、Pi3X、SAM3、認証済みCodexが必要。ヘッドレスLinuxでプレビューする場合はXvfbが必要。

## 実行条件

- READMEのCLI例は、リポジトリルートから入力動画 `data/my_room.mp4` を使い、初回のマシンプロファイルと未使用のbundle/runディレクトリがある前提。既存プロファイルがある場合は保持してシーンファイルだけ作成する。READMEはコマンドを1行ずつ実行し、エラー時に停止し、最終実行前にプレビューを確認するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
pip install -e ".[pipeline]"
aha3d init --scaffold-run runs/my_room/run.json
aha3d prep --source data/my_room.mp4 --out data/my_room/pi3x
aha3d check-config --config runs/my_room/run.json
aha3d run --config runs/my_room/run.json --dry-run
aha3d run --config runs/my_room/run.json
```
最後に `runs/my_room/appearance/materials_result.json` の `scene` が示すBlenderファイルを開く。READMEによると、`geometry/geometry_result.json` の `completed_G` はカバレッジとレンダーレビューの記録で、正式な受け入れは保留。`quality_status` と `unresolved_quality_findings` も個別に確認する。

## 変更履歴

- 2026-12-27: 初回登録
