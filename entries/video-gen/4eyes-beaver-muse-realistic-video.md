---
name: "Muse Realistic Video"
genre: "video-gen"
url: "https://github.com/4eyes-Beaver/Muse-Realistic-Video"
license: "MIT"
flags: ["unverified"]
risk_notes: "MITライセンスの対象はskillとpromptsのみ。動画・プレビューは対象外。Muse Video 2の利用権が必要で、実用性や再現性は独立検証されていない。"
repo: "4eyes-Beaver/Muse-Realistic-Video"
stars: 0
forks: 0
open_issues: 0
size_kb: 45680
language: "unknown"
created: "2026-12-25"
updated: "2026-12-25"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136376196501741776"]
fetched_at: "2026-12-26T04:14:34.564692+00:00"
---

# Muse Realistic Video

## 出来ること

- Muse Video 2で生成した4つのクリップをつなぎ、色や音声を修正する制作方法を扱う。READMEは、スキルと作例動画の全プロンプトを案内している。

## 目的・背景

- 作者は、撮影されたように感じられる場面を作り、独立したクリップ間で生じる色や音声の不一致を修正するための手法として紹介している。

## 依存関係

- Muse Video 2へのアクセスが必要。READMEではClaude Code利用者向けにスキルの配置手順を示し、色と音声の修正にはClaude Codeとffmpeg-skillを使ったと説明している。

## 実行条件

- README記載のClaude Code向け手順は、GitHubリポジトリを`~/.claude/skills/muse-realistic-video`へcloneする方法。Muse Video 2の利用権は別途必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeを使う場合はリポジトリを`~/.claude/skills/muse-realistic-video`へcloneし、スキルを追加して独自の場面を依頼する。手法と修正工程は`SKILL.md`、作例のプロンプトは`examples/jay-prompts.md`にあるとREADMEが案内している。

## 変更履歴

- 2026-12-26: 初回登録
