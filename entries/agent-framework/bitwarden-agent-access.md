---
name: "Agent Access"
genre: "agent-framework"
url: "https://github.com/bitwarden/agent-access"
flags: ["unverified"]
risk_notes: "READMEではearly preview段階で、APIとプロトコルが変更される可能性があると説明されています。また、LLMやAIエージェントへ機密認証情報を直接入力しないよう注意し、可能な場合はaac runによる環境変数注入を案内しています。"
repo: "bitwarden/agent-access"
stars: 784
forks: 37
open_issues: 40
size_kb: 26208
language: "Rust"
created: "2025-12-19"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mingzi206/status/2123297667916931546"]
fetched_at: "2026-12-24T19:30:46.890808+00:00"
---

# Agent Access

## 出来ること

- パスワードマネージャーの認証情報を、保管庫全体を公開せずにリモートシステムへ渡すための仕組みを提供します。CLIではBitwarden CLIとの接続、ドメインまたは保管庫アイテムIDによる認証情報取得、取得した認証情報を子プロセスの環境変数へ注入する操作が案内されています。Rust SDKのほか、Python向けUniFFIバインディング、JavaScript/WASMクライアントの例もあります。

## 目的・背景

- リモートシステムと認証情報プロバイダーの間にエンドツーエンド暗号化トンネルを作り、認証情報を限定して利用できるようにすることを目的としています。READMEは、LLMやAIエージェントへ機密認証情報を直接入力しないよう注意しています。

## 依存関係

- Bitwarden CLIとの利用には、`bw`コマンドがPATH上にインストールされていることが前提です。READMEには`bw`なしで試せるexampleプロバイダーも記載されています。

## 実行条件

- READMEに記載されたCLI配布対象はmacOS（Apple Silicon、Intel）、Linux（x86_64）、Windows（x86_64）です。SDK例としてPython（UniFFI）、JavaScript/WASM、Rustが掲載されています。各環境の詳細なバージョン要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのBitwarden CLI手順では、認証情報プロバイダー側で`aac listen`を起動してペアリングトークンを作成し、リモート側で`aac connect --token <pairing-token> --domain example.com --output json`などを実行します。子プロセスへ環境変数として渡す場合は、`aac run --domain example.com --env DB_PASSWORD=password --env DB_USER=username -- psql`の形式が示されています。

## 変更履歴

- 2026-12-24: 初回登録
