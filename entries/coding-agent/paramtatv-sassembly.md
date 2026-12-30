---
name: "Sassembly（संस्कृतयन्त्रम्）"
genre: "coding-agent"
url: "https://github.com/paramtatv/sassembly"
repo: "paramtatv/sassembly"
license: "AGPL-3.0"
stars: 9
language: "SAS"
created: "2026-09-25"
updated: "2026-12-21"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 53
size_kb: 24155
archived: false
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/sanskritAI/status/2138272321454694408"]
fetched_at: "2026-12-30T15:48:11.757424+00:00"
---

# Sassembly（संस्कृतयन्त्रम्）

## 出来ること

- SassemblyはSanskrit語のキーワードとkāraka sigils（格標識）を使う命令セット／システム言語。コンパイラはSassemblyで書かれ、bare-metal RISC-V RV64を対象とする。READMEは、LinuxおよびmacOSでプログラムをビルド・実行するネイティブパッケージを案内し、AIエージェント向けガイドも掲載している。

## 目的・背景

- READMEでは、オペランドの役割を位置順ではなく格標識で示す設計、名前付き診断、安全性、セルフホスティングを説明している。投稿者は無料コースの動画で、MCPプラグインを用いたエージェントによるSassemblyコード作成を紹介すると述べている。

## 依存関係

- README記載のネイティブパッケージの実行に必要なものはPOSIX sh、awk、od、grep、およびsha256sumまたはshasum。

## 実行条件

- README記載のv1.2.1ネイティブパッケージ対象はLinux x86-64、macOS arm64（Apple silicon）、macOS x86-64（Intel）。パッケージにはStage 1コンパイラとRV64-to-native translatorが含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、対象OS・アーキテクチャ用のv1.2.1パッケージとSHA256SUMSファイルを取得し、sha256sum（macOSではshasum -a 256）でチェックサムを照合して展開する。その後、例のソースをbin/sassembly-buildでビルドし、bin/sassembly-runで実行する。

## 変更履歴

- 2026-12-30: 初回登録
