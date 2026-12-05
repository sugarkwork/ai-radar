---
name: "Create Blender Story Video"
genre: "3d-motion"
url: "https://github.com/yoruuuchan/create-blender-story-video"
repo: "yoruuuchan/create-blender-story-video"
license: "MIT"
stars: 37
language: "Python"
created: "2026-07-30"
updated: "2026-11-23"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 199
archived: false
flags: ["unverified"]
risk_notes: "正式な断点レンダリング監督器はWindows + PowerShell対応。その他の環境での正式レンダリング再開は未検証。Blender GUI/MCPとDaVinci Resolve GUI/APIは対象マシンでの統合確認が必要。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CY160909/status/2124632516447600991"]
fetched_at: "2026-11-23T12:19:04.567854+00:00"
---

# Create Blender Story Video

> 出典の確認日時: 2026-11-23 12:18 UTC ～ 2026-11-23 12:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、創作アイデアや既存の視覚資料から、スタイル固定、絵コンテ、AI参照画像、Blenderシーン、再開可能なレンダリング、読み取り専用の進捗ページ、DaVinci Resolveでの編集、SHA-256に紐づく完成動画QAまでを支援するAgent Skill。5種類のJSON Schema、プロジェクト状態の検証、レンダリング監督、PNGフレーム検証、H.264/H.265エンコード、メディア検証スクリプトを含む。

## 目的・背景

- 制作状態をスキーマとファイル間の整合性で管理し、レンダリング再開や完成動画の検証を行うBlender映像制作向けSkill。共同制作が既定モードで、スタイル・絵コンテ、参照画像、Blenderプレビューの段階で確認する。

## 依存関係

- READMEでは、FFmpegにlibx264とlibx265が必要で、sRGB PNGからRec.709への実変換にはzscaleが必要と説明している。Blender GUI制作にはBlenderと設定済みBlender MCP、編集にはDaVinci Resolve MCPまたは公式Lua/PythonスクリプトAPIを使う。これらのアプリやMCPを自動インストールする機能はない。

## 実行条件

- JSON検証、フレーム検証、エンコード、メディアQAはPython 3.11以上でWindows/Linux/macOSに対応し、CIはUbuntuをカバー。正式な再開可能レンダリング監督器はWindows + PowerShell対応。その他の環境での正式レンダリング再開は未検証。モニターの最近のフレームのプレビューには任意でPillowが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SkillをREADME記載のCodex、Claude Code、またはQoder向け手順で配置する。プロジェクトルートに対して `python /path/to/skill/scripts/validate_project.py --project-root /path/to/project` で契約を検証し、対応環境では `render_supervisor.py` またはWindows用 `resume-render.ps1` でレンダリングする。続いて `verify_frames.py --update-status`、`encode_media.py`、`verify_media.py` と `validate_project.py` を実行してフレーム・成片・QAを確認する。READMEのコマンド例では `/path/to/skill` と `/path/to/project` は実際の配置先に置き換える。

## 変更履歴

- 2026-12-05: 初回登録
