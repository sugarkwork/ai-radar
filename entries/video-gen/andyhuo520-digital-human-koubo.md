---
name: "Digital Human Koubo"
genre: "video-gen"
url: "https://github.com/andyhuo520/digital-human-koubo"
flags: ["unverified"]
risk_notes: "制作結果と品質評価は作者の報告。再現性は未確認。Claude Code は作者がテスト済みとし、Codex 等は動作見込みとしている。Renoise の料金体系は添付資料では不明。"
repo: "andyhuo520/digital-human-koubo"
stars: 2460
forks: 540
open_issues: 8
size_kb: 21994
language: "TypeScript"
created: "2026-10-26"
updated: "2026-10-31"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Chenfacai0/status/2133989421716258874"]
fetched_at: "2026-12-23T09:19:11.759600+00:00"
---

# Digital Human Koubo

## 出来ること

- 固定の人物設定を persona.json に保存し、台本の分割、口パク動画生成、字幕、音声統一、Remotion 編集、表紙の挿入を行う構成。作者によれば生成前にクレジット見積もりを提示し、最初の区間を確認してから一括生成する。

## 目的・背景

- 同じ人物の動画を継続制作し、区間ごとの音声差や字幕の焼き込みを検査することを目的とする。作者は whisper による台本照合と区間ごとの4フレーム確認を説明している。

## 依存関係

- Renoise MCP、ffmpeg、whisper、Python、Node、Remotion。口パク生成には Renoise 経由の Grok Video 1.5 を使用すると記載。

## 実行条件

- Agent Skills の読み込み、リモート MCP 接続、ローカルコマンド実行が必要。Renoise はブラウザログイン方式で API キー不要と README に記載。Codex での動作は作者の期待にとどまる。人物背後の文字合成には macOS Vision を使用。

対応言語: 作者は英語、日本語、韓国語、フランス語、スペイン語、アラビア語をテストしたと報告。（出典: https://github.com/andyhuo520/digital-human-koubo）
日本語対応: 動画の多言語制作で日本語をテスト済みと作者が報告。日本語単独の評価値は不明。（出典: https://github.com/andyhuo520/digital-human-koubo）

## 最短手順

- 対応エージェントに SKILL.md を含む Skill を読み込ませ、Renoise MCP を接続する。ffmpeg・Python・Node・whisper の準備を確認し、素材と内容を渡す。スタイルと尺を選び、見積もりを承認して最初の区間を確認する。続いて残りの生成、編集、レンダリングを進める。

## 変更履歴

- 2026-12-23: 初回登録
