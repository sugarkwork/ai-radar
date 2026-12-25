---
name: "Symphony"
genre: "coding-agent"
url: "https://github.com/Knoir-0/symphony"
flags: ["unverified"]
risk_notes: "README記載のライセンスは Apache-2.0 または MIT の選択制。GitHub APIの検出値は Apache-2.0。機能・性能は作者の説明に基づき、500ms未満の中断時間や通信範囲などは独立実測していない。"
repo: "Knoir-0/symphony"
stars: 2
forks: 0
open_issues: 0
size_kb: 17247
language: "Rust"
created: "2026-12-04"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133549776222175731"]
fetched_at: "2026-12-25T03:07:20.230995+00:00"
---

# Symphony

## 出来ること

- READMEによると、macOS・Linux・Android端末をmDNSまたは手動IP等で検出・ペアリングし、mTLSで接続する。Conductorがエージェントのツール呼び出し、サブエージェントへの委任、タスクDAG計画を管理する。SKILL.mdとローカルMCPサーバーを利用できる。定期実行、Git worktreeでの編集・ビルド・テスト、GGUF推論とLAN内モデルキャッシュも説明されている。コード実行は明示的に有効化した開発ホストに限定される。

## 目的・背景

- 作者は、個人端末の空き計算資源を協調利用し、端末使用時には推論を中断して作業を再キューする設計として説明している。モデル重み、プロンプト、リポジトリ、端末間通信をローカルネットワーク内に保持することを設計目標としている。

## 依存関係

- Rust 1.80以上、Node.js 20以上とnpm。推奨のmise設定ではNode.js 26とJDK 21を指定。AndroidビルドにはJDK 21、SDK/NDKが必要。macOS/LinuxのGGUF推論にはPATH上のllama-serverを使用する。LinuxのTauriビルドにはWebKitGTK等のシステム依存関係がある。

## 実行条件

- 対応表はmacOS arm64、Linux x86_64/arm64、Android arm64-v8a。macOSはMetal、LinuxはCUDA/VulkanまたはVulkan/ARM NEON、AndroidはNDK/JNI経由のllama.cppを使用すると記載。Windows対応の記載はない。ライセンスはREADME上Apache-2.0またはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発手順では、リポジトリ直下で `mise install`、`mise run build` を実行する。テストは `mise run test`。GUI開発時は `mise run app:install`、`mise run app:dev`。直接ビルドする場合は `cargo build --workspace`。デーモンのコード実行を有効にする起動例は `cargo run -p symphony-daemon -- --enable-code-exec` で、READMEは信頼できる主要開発端末でのみ有効化するよう案内している。

## 変更履歴

- 2026-12-25: 初回登録
