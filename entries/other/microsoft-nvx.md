---
name: "NVX"
genre: "other"
url: "https://github.com/microsoft/nvx"
repo: "microsoft/nvx"
license: "MIT"
stars: 925
language: "Rust"
created: "2026-08-27"
updated: "2026-12-23"
forks: 79
open_issues: 76
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 143911
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131785628065161286"]
fetched_at: "2026-12-27T08:00:22.311422+00:00"
---

# NVX

## 出来ること

- 信頼できないワークロードを、ハードウェアによる隔離を使う軽量マイクロVM内で実行する。Linuxをゲストとして動かし、NVXのCLIまたはRustライブラリから利用できる。READMEにはAlpine、Ubuntu、Azure Linuxのユーザーランドを起動する例がある。

## 目的・背景

- Microsoft ResearchのMSR Systems Research GroupとAzure Research - Systemsが共同開発し、Nanvixの研究成果を基礎としている。READMEは、信頼できないワークロードをハードウェアで隔離して実行する用途を説明している。

## 依存関係

- READMEのQuick StartではGitとRust（rustup経由でCargoを導入）が必要。LinuxではKVMまたはMSHVへの読み書きアクセス、WindowsではWindows Hypervisor Platformが必要。初回実行時のパッケージ取得にはホストのcurlとtarを使う。

## 実行条件

- README記載のQuick StartはLinux/KVM、Linux/MSHV、Windows/WHPに対応する。初回実行では、クローンしたリビジョンに対応するCIリリース、または最も近いfirst-parent ancestorのリリースから、ホスト向けNVXパッケージを取得する。ソースからビルドする場合はOpenVMMサブモジュールの初期化が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/KVMでは、リポジトリをcloneし、`cargo build --release --locked --features cli --manifest-path nvx/Cargo.toml --target-dir nvx/target`を実行してから`nvx/target/release/nvx run`を起動する。WindowsではREADME記載のPowerShellコマンドで同じCLI機能をビルドし、`nvx\target\release\nvx.exe run`を実行する。Linux/MSHVでは起動時に`--hypervisor mshv`を指定する。

## 変更履歴

- 2026-12-27: 初回登録
