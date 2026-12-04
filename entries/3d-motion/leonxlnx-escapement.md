---
name: "ESCAPEMENT — BlenderをPythonで駆動して制作した36秒の短編映像と再現用ツール群"
genre: "3d-motion"
url: "https://github.com/Leonxlnx/escapement"
repo: "Leonxlnx/escapement"
license: "MIT"
stars: 213
language: "Python"
created: "2026-11-08"
updated: "2026-11-08"
forks: 28
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1282
archived: false
flags: ["unverified"]
risk_notes: "再現にはWindows、Blender 5.2、PATH上のffmpegが必要。音源ファイルは同梱されず、指定音源の取得が必要。READMEによると特定のノートPC向けに調整され、iGPUではレンダリングに何時間もかかる場合がある。READMEはClaude Code (Opus 5.5) と記載しているが、そのモデル名や性能は独立確認していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:34:22.087276+00:00"
---

# ESCAPEMENT — BlenderをPythonで駆動して制作した36秒の短編映像と再現用ツール群

## 出来ること

- READMEによると、ギアや車、渓谷、寺院などの3DシーンをPythonスクリプトで生成し、Blenderでレンダリングして、映像編集・カラーグレーディング・音声ミックスを行う36秒の短編映像プロジェクト。レンダリング用のGPUロック、レンダーキュー、露出チェック、編集・ミックス用ツールも含む。README記載の制作例と機能であり、独立した再現確認はしていない。

## 目的・背景

- 作者は、Claude Code (Opus 5.5)を使い、統合GPU搭載ノートPC上でBlender 5.2をPythonからヘッドレス駆動し、短編映像を制作したと説明している。複数のEEVEEレンダーを同時実行するとGPUエラーが発生した経験から、各Blender実行をGPUロックで直列化する設計にしたという。

## 依存関係

- README記載の要件はWindows、Blender 5.2、PATH上のffmpeg。Blender付属Pythonにnumpyが含まれるとしている。音声ファイルは別途取得が必要で、audio/manifest.jsonに出典とライセンスを記載している。

## 実行条件

- READMEでは、BLENDER環境変数にblender.exeを設定し、音声素材を指定の場所に用意してから実行する手順を案内している。iGPUでのレンダリングは何時間もかかる場合があり、パスやタイミングは特定のノートPC向けに調整されているため、環境に応じたサンプル数やボリューム設定の調整が必要になることがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの再現手順: 1) BLENDERにblender.exeのパスを設定。2) audio/manifest.jsonの音源を指定名でaudio/sfx/とaudio/music/に用意。3) 静止画を試す: `python tools/rb.py shots/act1_gears.py -- --shot 1A --stills 30 --pct 50`。4) `python tools/render_queue.py`でショットをレンダリング。5) `python tools/make_edl.py`、`python tools/make_cues.py`、`python tools/assemble.py`で編集とミックスを組み立てる。READMEでは一度に一つのBlenderプロセスを実行するよう案内している。

## 変更履歴

- 2026-12-04: 初回登録
