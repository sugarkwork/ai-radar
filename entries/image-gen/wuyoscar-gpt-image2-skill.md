---
name: "GPT Image · Prompt gallery + skills + CLI"
genre: "image-gen"
url: "https://github.com/wuyoscar/GPT-Image2-Skill"
repo: "wuyoscar/GPT-Image2-Skill"
license: "MIT"
stars: 6402
language: "Python"
created: "2026-04-22"
updated: "2026-12-15"
forks: 503
open_issues: 4
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 21
size_kb: 562986
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:28:25.644591+00:00"
---

# GPT Image · Prompt gallery + skills + CLI

## 出来ること

- READMEによると、191件のプロンプト例を31カテゴリに収録したギャラリー、2つのAgent Skills、CLIを提供する。`gpt-image`で画像生成を依頼すると、ギャラリーから近い例を探して主題に合わせて調整する。参照画像からプロンプトを作る`get-prompt-from-image`も案内されている。READMEにはClaude Code / Codex、OpenClaw、Hermes AgentなどのSkill対応ランタイムが記載されている。

## 目的・背景

- 画像生成時にスタイル例を選び、プロンプト作成に利用するためのギャラリーとツールをまとめたプロジェクト。READMEは英語と中国語で提供される。

## 依存関係

- 添付READMEで確認できる範囲に、必要な依存パッケージの一覧は記載されていない。

## 実行条件

- READMEのバッジにPython 3.11以上とある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、エージェントに「gpt-image」で画像を依頼し、スタイルを指定する。CLIの例は`gpt-image --model bytedance-seed/seedream-5-5 --size 1k --aspect-ratio 3:4 --format png -p "$PROMPT" -f tram-print.png`。READMEは各コマンドが有料リクエストを送ると説明している。

## 変更履歴

- 2026-12-22: 初回登録
