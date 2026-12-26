---
name: "AutoCua"
genre: "agent-framework"
url: "https://github.com/ComputerUseAgent/AutoCua"
repo: "ComputerUseAgent/AutoCua"
license: "MIT"
stars: 2497
language: "Rust"
created: "2026-10-08"
updated: "2026-12-26"
forks: 95
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 37021
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「ブラウザー操作でSelenium等が不要」「USB/Wi-Fiで実機を操作」「複数モードを連携」「各種プロバイダーの対応条件」は、添付READMEだけでは具体的な仕組みや条件を確認できない。READMEは対応モードとプロバイダー名を挙げているが、投稿にある個別の効果・接続条件まで裏付けるものではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136831670242422934"]
fetched_at: "2026-12-26T15:23:56.825914+00:00"
---

# AutoCua

## 出来ること

- READMEでは、デスクトップアプリ、ブラウザー、コーディング、iOS、Android向けのエージェントを案内し、`run_agent` の `mode` として `computer use`、`browser`、`coder`、`mobile use, ios`、`mobile use, android` を記載している。ターミナルからの実行例と、UIを起動して設定画面でAPIキーを入力する例もある。READMEの説明・デモは作者によるもの。

## 目的・背景

- READMEは、エージェントをユーザーの画面とは別の画面で動かし、必要な操作の段階でユーザーが関与する設計を掲げている。実際の効果や投稿にあるモード間連携の挙動は、添付READMEの記述だけでは独立確認できない。

## 依存関係

- READMEのpip導入例は `pip install AutoCua`。Linuxではpip導入前にシステムパッケージが必要とし、詳細を `agent_capabilities.md` に案内している。依存パッケージの全一覧は添付READMEにない。

## 実行条件

- READMEによるとPython 3.11以上が必要。macOS・Windows・Linux向けのセットアップスクリプトを案内し、Linuxのpip利用には追加のシステムパッケージが必要としている。作者は、実際のPCとログイン済みアカウントを操作するため、重要な用途では安全上の制限を読むよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の最小導入例は `pip install AutoCua`。スクリプトでは `from AutoCua.agent_launcher import run_agent` を読み込み、`run_agent(mode="browser", provider="openrouter", model="gemini-3.8-flash", task="Find a cheap flight to Tokyo")` のように呼び出す。APIキーは `.env` から読み込む例があり、UI利用時は設定画面で入力する。

## 変更履歴

- 2026-12-26: 初回登録
