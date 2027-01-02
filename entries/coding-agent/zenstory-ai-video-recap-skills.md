---
name: "Video Recap Skills"
genre: "coding-agent"
url: "https://github.com/zenstory-ai/video-recap-skills"
repo: "zenstory-ai/video-recap-skills"
license: "MIT"
stars: 749
language: "Python"
created: "2026-05-02"
updated: "2026-12-31"
forks: 128
open_issues: 1
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 49
size_kb: 30965
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能・効果をプロジェクト作者が説明した資料であり、記載どおりの実用性や再現性は独立確認していない。READMEの末尾が入力内で途切れているため、ライセンス本文や利用条件の詳細は確認できていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136696424876372362"]
fetched_at: "2027-01-02T00:33:45.249493+00:00"
---

# Video Recap Skills

## 出来ること

- READMEの説明では、動画の字幕・フレームを確認して編集計画を作り、精剪、人声分離、横動画の縦向け再構図、配音・ミックス・字幕、動画レンダリングを行うAgent向けスキル集。ローカルの品質確認レポートと、剪映／CapCutで編集を続けられる複数トラック草稿も出力する。短尺混剪、原声対話編集、短尺解説、長編の連続解説向けの4種類の手順を収録。これらはREADMEに記載された機能で、独立した実機評価ではない。

## 目的・背景

- READMEによると、編導上の判断をマルチモーダルAgentに任せ、決定的な音声・動画処理をローカルCLI群にまとめる設計。作業を共通のtimeline.jsonで連携し、変更箇所を局所的に再実行することを狙っている。

## 依存関係

- READMEに記載された基本条件はPython 3.10以上、PATH上のffmpeg／ffprobe。主な依存パッケージはnumpy、scipy、opencv-python-headless、onnxruntime、demucs、Pillow。基本編集・レンダリング・物理的な品質確認はPython標準ライブラリとffmpegだけでも実行可能と説明されている。YuNet／YOLOX-sのモデル重みは初回利用時にダウンロードしてキャッシュする。Node環境があればRemotionテンプレートで動的な文字演出をレンダリングする。

## 実行条件

- README記載の対応AgentはClaude Code、Google Antigravity、Codex CLI、OpenCode、OpenClaw。コア処理はローカル実行が基本で、クラウド音声認識やクラウド配音用の環境変数を設定した場合は外部リクエストを行う。OS別の対応範囲はREADMEの該当箇所では網羅的に示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：Python 3.10以上とffmpeg／ffprobeを用意し、リポジトリで `pip install -e .` を実行。必要に応じて `python3 scripts/smoke_models.py --download yunet yolox_s` でモデルを取得・検証し、利用するAgentに対応する方法で2つのスキルを導入する。導入後、動画ファイルのパスと編集したい内容をAgentへ自然言語で伝える。

## 変更履歴

- 2027-01-02: 初回登録
