---
name: "xhs-check"
genre: "coding-agent"
url: "https://github.com/oil-oil/xhs-check"
repo: "oil-oil/xhs-check"
license: "MIT"
stars: 197
language: "Python"
created: "2026-12-14"
updated: "2026-12-18"
forks: 13
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 181
archived: false
flags: ["unverified"]
risk_notes: "作者报告的一次修改后重发案例包含多项同时变更，无法单独归因，也不构成流量恢复保证。README 标注 macOS 已测；Windows/Linux 未实测。内置画面与封面 OCR 依赖 swiftc 和 Vision，在 Windows/Linux 不支持，可导入外部 OCR 结果。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133162824218083614"]
fetched_at: "2026-12-25T23:31:30.757204+00:00"
---

# xhs-check

## 出来ること

- 投稿前にタイトル、简介、字幕、録画画面、カバーを確認し、指摘箇所、タイムコード、簡単な修正案、判断の確信度を含むレポートを出す。終了コードは PASS=0、WARN=10、BLOCK=20。動画の画面と音声字幕を確認するには `--video` と必要に応じて `--srt` を指定する。投稿後は审核・分发・内容のデータを別々に記録してルールの校正に利用できる。再生数診断も提供するが、低再生だけではプラットフォームの制限を確認できない。

## 目的・背景

- 小红书向けに、投稿前のリスク確認と投稿後の振り返りを行うローカル実行の Agent Skill。README は、プラットフォームの明記したルールと作者の単一アカウントでの観察を区別し、作者経験由来のルールは利用者のデータで校正するまで確信度を最大50%に抑えると説明している。

## 依存関係

- README の機能別依存関係は次のとおり。タイトル・简介・字幕の確認、同源測定、校正、初期化は Python 3.10 以上。画面の動態測定は ffmpeg と ffprobe。内蔵画面・カバーOCRは swiftc と Vision。

## 実行条件

- README では macOS の機能はテスト済み。Windows/Linux は未実測で、コードにプラットフォーム依存の前提はないと記載されている。内蔵画面・カバーOCRは Windows/Linux 非対応で、外部OCR結果を `--ocr-json` と `--cover-json` で読み込める。データはローカルで処理し、個人データは既定で `~/.xhs-check/` に保存。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `npx skills add .` を実行するか、リポジトリ全体を Agent ホストの Skill ディレクトリへ配置する。インストール後、Agent に小红书投稿前の動画確認を依頼する。コマンド例として README は `python3 scripts/diagnose_throttle.py --views 40 --elapsed-hours 8 --history-views 900,1000,1100 --under-100` を掲載している。

## 変更履歴

- 2026-12-25: 初回登録
