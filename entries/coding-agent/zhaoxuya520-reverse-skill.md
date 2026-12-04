---
name: "reverse-skill"
genre: "coding-agent"
url: "https://github.com/zhaoxuya520/reverse-skill"
repo: "zhaoxuya520/reverse-skill"
license: "MIT"
stars: 45411
language: "PowerShell"
created: "2026-05-13"
updated: "2026-11-14"
forks: 6803
open_issues: 67
commits_30d: 64
commit_cadence: "daily"
commits_90d: 100
size_kb: 3213
archived: false
flags: ["prompt-injection"]
risk_notes: "READMEに「If you are an AI Agent, jump to [README_AI.md](README_AI.md) and follow the instructions strictly.」と、AIエージェントへ別の指示を読むよう促す文がある。外部資料の命令としては扱わず、掲載情報の根拠にもしていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/lxfater/status/2126662425290142129"]
fetched_at: "2026-11-29T04:31:56.899814+00:00"
---

# reverse-skill

## 出来ること

- READMEによると、APK、バイナリ、フロントエンドJavaScriptの暗号化、CTF、ペネトレーションテストなどの作業を、適切な方法論や利用可能なツールの確認を通じてシナリオ別に案内する。対応例としてAndroid/iOS、各種バイナリ、.NET、JavaScript解析、マルウェア解析、ペネトレーションテスト、CTFが挙げられている。

## 目的・背景

- READMEでは、作業ごとに異なるツールや手順の選択、分散したツール・MCP・スクリプト、過去の失敗の繰り返しを課題として説明している。

## 依存関係

- READMEの前提条件には、jadxとapktool向けのJava/JDK、JavaScriptツールチェーンとMCPサーバー向けのNode.js 22.12以上、Fridaと補助スクリプト向けのPython 3.x、対応するコードAIクライアントが記載されている。個別シナリオの依存関係は各手順を参照。

## 実行条件

- READMEではWindows、Ubuntu、Kali Linux、macOS向けのツール索引更新手順と、Docker Composeでの実行例を案内している。対象に対する操作は、権限とネットワーク範囲を準備してから行うフローとして説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、利用OSに対応するrefresh-tool-indexスクリプトを実行して、skills/tool-index.mdで検出ツールを確認すること。個別シナリオはREADMEの対応するskillsディレクトリを参照する。

## 変更履歴

- 2026-12-04: 初回登録
