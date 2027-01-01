---
name: "claude-gemini-gpt-together"
genre: "agent-framework"
url: "https://github.com/51bodila/claude-gemini-gpt-together"
repo: "51bodila/claude-gemini-gpt-together"
license: "MIT"
stars: 11
language: "JavaScript"
created: "2026-11-26"
updated: "2026-11-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 283
archived: false
flags: ["unverified"]
risk_notes: "X投稿の「GPT単独より5.95倍小さい／最大20倍速い」という性能比較、および投稿記載のモデル名・自動切替の説明は、添付READMEから確認できないため採用情報として扱わない。CLIごとの利用可否や上限は各アカウントのプランに依存する。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/NFT_Chen/status/2126066916116799539"]
fetched_at: "2027-01-01T07:27:27.110736+00:00"
---

# claude-gemini-gpt-together

## 出来ること

- Claude Code、OpenAI Codex CLI、Google Antigravity CLIを補助スクリプトで連携し、各CLIにログイン済みのアカウントとそのプラン上限を使って、役割に応じてタスクを依頼できる。READMEでは、/swarmによる2〜5個の独立タスクの並列実行、/loopによるテスト・レビュー・修正の最大3ラウンド、/graphによるMermaid形式の計画表示が説明されている。利用可能なモデルはプランによって異なる。

## 目的・背景

- Claude、GPT、Geminiを別々のCLIで使う場合に、リード役のCLIから他のCLIへ補助スクリプト経由で依頼し、役割分担やレビューを行うための仕組みとしてREADMEに説明されている。

## 依存関係

- Node.js 18以降。npmパッケージは不要。利用する各CLI（Claude Code、OpenAI Codex CLI、Google Antigravity CLI）のうち、少なくとも1つが必要。各CLIのアカウント認証と利用可能モデルは各サービスのプランに依存する。

## 実行条件

- Windows、macOS、Linuxに対応するとREADMEに記載。導入はリポジトリをcloneしてnode install.jsを実行する手順。READMEには、WindowsとLinuxでNode.js 18および22のCIテスト、macOS実機でのテスト、Windows 11での各モデルのライブ呼び出しを実施したとの記載があるが、これはREADME作者の報告であり独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：リポジトリをcloneし、ディレクトリへ移動してnode install.jsを実行する。利用するCLIでそれぞれ一度ログインした後、リード役のCLIからタスクを依頼する。例：git clone https://github.com/51bodila/claude-gemini-gpt-together、cd claude-gemini-gpt-together、node install.js。

## 変更履歴

- 2027-01-01: 初回登録
