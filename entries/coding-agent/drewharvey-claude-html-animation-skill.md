---
name: "claude-html-animation-skill"
genre: "coding-agent"
url: "https://github.com/drewharvey/claude-html-animation-skill"
repo: "drewharvey/claude-html-animation-skill"
license: "MIT"
stars: 5
language: "JavaScript"
created: "2026-05-01"
updated: "2026-10-21"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 486
archived: false
flags: ["unverified"]
risk_notes: "READMEのインストール・利用手順を掲載。記載された動作や動画出力の実用性・再現性は未確認（unverified）。READMEではmacOS/LinuxとPOSIX shellを前提とし、WindowsではWSLまたはPowerShell相当のコマンドを案内。h2vの導入条件・利用条件の詳細はこのREADME抜粋からは確認できない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:42:17.443158+00:00"
---

# claude-html-animation-skill

## 出来ること

- READMEによると、Claude CodeにHTML/CSS/JavaScriptによる自己完結型アニメーションの作成を指示するスキル。生成物は単一HTMLファイルで、色のCSSカスタムプロパティ、アニメーションのタイミング、操作バーなどの設計指針を含む。動画書き出しは別のhtml-to-video CLI（h2v）を使い、MP4、MOV、WebM、GIFなどへの出力を案内する。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- HTMLファイルをブラウザーでプレビュー・調整し、その後必要に応じて動画に書き出す制作ループをClaude Code上で支援する。

## 依存関係

- Claude Codeスキル。動画書き出しには別配布のhtml-to-video CLI（h2v）が必要。その他の実行依存関係の詳細はREADME抜粋から確認できない。

## 実行条件

- READMEはmacOS/LinuxとPOSIX shell（zsh/bash）を前提にインストール手順を記載。WindowsではWSLまたはPowerShell相当のコマンドを使うよう案内している。スキル登録後は新しいClaude Codeセッションを開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 個人利用では `git clone https://github.com/drewharvey/claude-html-animation-skill.git ~/.claude/skills/html-animation` で配置し、新しいClaude Codeセッションを開始する。プロジェクト単位では `your-repo/.claude/skills/html-animation` を作成し、`SKILL.md` と `assets` をコピーする。利用時はアニメーション作成を依頼し、必要ならブラウザーで調整後に動画書き出しを依頼する。動画書き出しにはh2vが必要。

## 変更履歴

- 2026-12-12: 初回登録
