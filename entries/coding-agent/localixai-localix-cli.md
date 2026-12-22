---
name: "Localix CLI (llx)"
genre: "coding-agent"
url: "https://github.com/localixai/localix-cli"
repo: "localixai/localix-cli"
flags: ["unverified"]
risk_notes: "起動時間・メモリ・ディスク使用量の比較はREADME記載の作者側計測で、Apple M5・macOS 26・llx 0.12.0などの条件に基づく。Linuxは未計測と記載されており、他環境での結果は未確認。"
stars: 432
forks: 18
open_issues: 0
size_kb: 34623
language: "Rust"
created: "2023-04-30"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 76
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135352917624230386"]
fetched_at: "2026-12-22T19:26:33.479774+00:00"
---

# Localix CLI (llx)

## 出来ること

- READMEでは、llxをターミナル、ACP対応エディター、CIで利用できるコーディングエージェントと説明している。bash、apply_patch、ask、agents、jobsのツールを使い、コードの検索・確認や変更、CIでのPR/MRレビューなどを行う。README掲載の性能値は作者側の計測値。

## 目的・背景

- READMEは、軽量で起動が速く、ターミナル・エディター・CIで使えるコーディングエージェントとして紹介している。性能比較はREADME記載の計測条件に限られ、他環境での再現性は確認されていない。

## 依存関係

- READMEによると、配布形態はRust製の単一バイナリ。npm経由の導入にはNode 18以上が必要。Windows版はベータで、Git for Windowsのbashを利用する。モデル利用にはChatGPTサインイン、OpenRouter、models.dev対応プロバイダーのキー、またはOllama・LM Studio・llama-serverなどを利用できる。

## 実行条件

- READMEではmacOSまたはLinux向けにインストールスクリプトを案内し、Windowsはベータ版として最新リリースのllx.exeとGit for Windowsを案内している。macOS・Linuxのコマンド実行はOSサンドボックス内と説明され、Windowsではサンドボックスがなくコマンドごとに確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://llx.sh/install | sh` でインストール。プロジェクトへ移動して `llx` を実行し、`/login` から利用するモデルプロバイダーにサインインする。READMEは `llx doctor` で不足項目を確認できるとしている。

## 変更履歴

- 2026-12-22: 初回登録
