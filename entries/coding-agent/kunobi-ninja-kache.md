---
name: "Kache"
genre: "coding-agent"
url: "https://github.com/kunobi-ninja/kache"
repo: "kunobi-ninja/kache"
license: "Apache-2.0"
stars: 1899
language: "Rust"
created: "2026-02-15"
updated: "2026-12-10"
forks: 102
open_issues: 63
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 32828
archived: false
flags: ["unverified"]
risk_notes: "キャッシュ対象は適格なコンパイル処理に限られ、再利用には入力・ツールチェーン・ビルド設定の一致が必要。README記載の性能値は特定のベンチマーク条件（Firefox 151、Kache 0.7.0、macOS/APFS）に基づく。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:45:43.308893+00:00"
---

# Kache

## 出来ること

- Rust、C/C++、CUDAのコンパイルキャッシュ。worktreeやCI間で一致するコンパイラ出力を復元し、ローカルキャッシュに加えてS3互換ストレージ、Google Cloud Storage、共有ファイルシステム、OCIレジストリで作業を共有できる。READMEによると、対応するビルド処理の自動キャッシュ、同じキャッシュキーのビルド共有、コンパイラプロセスの調整、ヒット・ミスの確認を提供する。実際の再利用には入力・ツールチェーン・ビルド設定の一致が必要で、非対応の呼び出しは通常どおり実行される。

## 目的・背景

- READMEは、worktreeやCIをまたいでコンパイラ出力を再利用し、再ビルドと重複したディスク使用を減らすツールとして説明している。Firefox 151、Kache 0.7.0、macOS/APFSのベンチマークでは、2つ目のworktreeが追加するデータ量を約3 GBと報告している。この数値は当該ベンチマーク条件でのREADME記載であり、一般的な性能保証ではない。

## 依存関係

- Cargo経由のインストールにはRust 1.95以降が必要。Kacheは対応するkache-engineコンパニオンもインストールする。Blaze連携を使う場合はBlazeクライアントを別途インストールする必要がある。

## 実行条件

- Linux、macOS、Windowsに対応するとREADMEに記載。ただしキャッシュ対象や既定動作はOS・ワークロードによって異なる。Rustの実行環境のほか、Cargoまたは対象のC/C++・CUDAビルド環境が必要。Unixでは初期設定時にCargoおよびC/C++用shimなどを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cargo install kache --locked` でインストールする（Rust 1.95以降が必要）。
2. `kache init` を実行してCargoのcompiler wrapperとバックグラウンドサービスを設定する。適用前に変更内容が表示される。
3. `kache doctor --probe` で、外部リモートに接続せず隔離されたローカルキャッシュでコンパイル・保存・復元を確認する。
4. 新しいターミナルを開き、プロジェクトで通常どおりCargoを使う。初回ビルドでキャッシュを作成し、条件が一致する対象処理が再利用される。

## 変更履歴

- 2026-12-10: 初回登録
