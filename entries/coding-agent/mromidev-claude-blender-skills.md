---
name: "Claude Blender Skills"
genre: "coding-agent"
url: "https://github.com/mromidev/claude-blender-skills"
repo: "mromidev/claude-blender-skills"
license: "MIT"
stars: 317
language: "Python"
created: "2026-10-25"
updated: "2026-10-25"
forks: 52
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 825
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:35:32.664772+00:00"
---

# Claude Blender Skills

## 出来ること

- READMEによると、Claude向けの3つのBlenderスキルが含まれ、ストーリーボード作成、シーン構築、ライティング、アニメーション、レンダリングを支援します。例として、夜のFPVドローン映像、森林を走る車の環境、雪の夜の短編映像のワークフローが紹介されています。これらの機能・制作時間・画質に関する説明はREADMEの作者による記述で、独立した再現確認ではありません。

## 目的・背景

- 各スキルは作者のYouTube動画で扱ったワークフローとスクリプトをまとめたものとREADMEに記載されています。動画を先に視聴しなくても利用できると作者は説明しています。

## 依存関係

- README記載の必要環境はClaude（Claude Code推奨）、Blender 4.4以降（制作物はBlender 5.2で作成）、Cycles用GPU、Python 3、PATH上のffmpegです。blender-filmの物理・音響工程ではnumpyとscipyが必要です。アセットは所有するもの、またはPoly HavenのCC0素材を使う想定で、有料アドオンは不要とされています。

## 実行条件

- Claude Codeではスキルを`~/.claude/skills`（Windowsは`$HOME\.claude\skills`）へ配置して再起動します。Claudeアプリでカスタムスキルを追加できる場合はスキルフォルダをzipでアップロードできます。通常のチャットでは`SKILL.md`の内容を貼り、必要に応じて`scripts/`内のスクリプトを追加します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、スキルを導入し、プロジェクトフォルダでClaude Codeを開き、BlenderのScriptingタブから`blender-film`スキルの`tools/bridge.py`を開いてRun Scriptを実行します。次にClaude Codeへ`blender-film`を使うよう指示し、アイデアと利用アセットを伝えてストーリーボードから開始します。各工程後に小さなテスト静止画を確認し、長時間レンダリングの前に確認を求める手順と説明されています。

## 変更履歴

- 2026-12-07: 初回登録
