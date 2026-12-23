---
name: "Claude Roblox Blender Skill (UIverse)"
genre: "coding-agent"
url: "https://github.com/VynoxGames/claude-roblox-blender-skill-uiverse"
repo: "VynoxGames/claude-roblox-blender-skill-uiverse"
license: "MIT"
stars: 136
language: "Python"
created: "2026-12-03"
updated: "2026-12-19"
forks: 19
open_issues: 2
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 4600
archived: false
flags: ["unverified"]
risk_notes: "処理時間、生成品質、三角形数などの結果例はREADMEの記載に基づき、独立検証していない。Hunyuan3D-2の商用利用条件は同モデルのライセンスを確認するようREADMEが案内している。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Ryrenz/status/2135709265532702744"]
fetched_at: "2026-12-23T19:43:13.051987+00:00"
---

# Claude Roblox Blender Skill (UIverse)

## 出来ること

- 参照画像から、色分け可能なパーツに分けたローポリのRoblox向け3Dモデルを作成し、パーツごとにメッシュを分けたFBXとして出力する手順を提供する。READMEでは、形状の生成はローカル実行のHunyuan3D-2、Blender内での向き・スケール調整、メッシュ修正、パーツ分割、トポロジー整理、FBX出力はClaudeが担うと説明している。

## 目的・背景

- キャラクター、クリーチャー、ペット、プロップの参照画像を、Roblox Studioで読み込んで色付けできるモデルにするためのClaude Skill。READMEは、正面・側面・背面・斜めの参照シートを確認用に使い、生成AIには最も明瞭な1方向の画像を渡すよう案内している。

## 依存関係

- README記載の要件はClaude Code、Blender 4.2以降、ClaudeからPythonを送れるBlender MCPコネクターまたは同等のアドオン、Hunyuan3D-2 WinPortable（YanWenKun版）と`tencent/Hunyuan3D-2mini`重み、VRAM 8 GB以上のNVIDIA GPU、測定グリッド用のPython 3とPillow、Roblox Studio。

## 実行条件

- WindowsではPowerShellでリポジトリをcloneし、`skills/*`を`$HOME\.claude\skills`へコピーする。macOS/Linux向けにもcloneと`~/.claude/skills`へのコピー手順がある。Hunyuan3Dの場所は`E:\AI\Hunyuan3D2_WinPortable`に置くか、`HY3D_ROOT`環境変数で指定してClaude Codeを再起動する。READMEによるとポータブル版はWindows専用で、他OSではHunyuan3D-2を別途導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. キャラクターの参照シートを用意する。2. Blenderを開いてClaudeとの接続を確認する。3. 空のプロジェクトフォルダーでClaude Codeを開き、参照シートを渡して`/blender-3d-uiverse`にRobloxモデル化とパーツ分割、チェックレンダーの指示を添えて実行する。4. 生成・整形・分割後のレンダーを確認し、`<Name>_Parts.fbx`を出力する。5. Roblox Studioの「File → Import 3D」から読み込み、パーツに色を付ける。READMEの詳細手順では、形状生成、Blenderでのクリーンアップ、複数方向からのレンダー確認、パーツ計測・作成、トポロジー整理、FBX出力の順に説明している。

## 変更履歴

- 2026-12-23: 初回登録
