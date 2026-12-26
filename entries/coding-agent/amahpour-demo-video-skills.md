---
name: "demo-video-skills"
genre: "coding-agent"
url: "https://github.com/amahpour/demo-video-skills"
repo: "amahpour/demo-video-skills"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-16"
updated: "2026-11-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 145
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FumiShingai/status/2123894703200592126"]
fetched_at: "2026-12-26T06:10:28.354223+00:00"
---

# demo-video-skills

## 出来ること

- READMEでは、実際のアプリ画面を録画し、タイムライン上のマークを使ってカット、字幕、ナレーション、音楽を加え、MP4とGIFを作る手順を案内している。Codex・Claude Codeなど向けに、全体の動画制作ワークフローを扱う`demo-video`と、Kokoroを使うローカルナレーション用の`voice-over`を収録。

## 目的・背景

- 画面録画から製品デモ動画を作る作業を、コーディングエージェント向けのスキルとスクリプトで進めるためのリポジトリ。READMEは、実際のアプリ状態を録画し、音声を動画のレンダリング前に確認するワークフローを説明している。

## 依存関係

- README記載の主な環境要件はXvfb、ffmpeg、ChromeまたはChromium、uv。Ubuntuではtmuxとfonts-noto-coreもインストール例に含まれる。ナレーションにはKokoro-82Mを使用し、Python 3.12の別venvで動かすと説明されている。

## 実行条件

- READMEによるとLinuxまたはWSL2が必要。macOSではDocker Desktopをインストールし、`in_docker.py`経由でコマンドを実行する案内がある。クイックスタートは環境チェック、新規プロジェクト作成、録画、編集の順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、`python3 skills/demo-video/scripts/check_env.py --deep`で環境を確認。`python3 skills/demo-video/scripts/new_project.py projects/sample`でサンプルを作成し、プロジェクト内から`uv run record.py --build ~/recordings/sample/take-1`、続けて`uv run edit.py --build ~/recordings/sample/take-1 --stills`と`uv run edit.py --build ~/recordings/sample/take-1 --gif`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
