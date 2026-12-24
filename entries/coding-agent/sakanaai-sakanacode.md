---
name: "Sakana Code"
genre: "coding-agent"
url: "https://github.com/SakanaAI/SakanaCode"
repo: "SakanaAI/SakanaCode"
license: "Apache-2.0"
stars: 345
language: "Rust"
created: "2026-12-10"
updated: "2026-12-24"
forks: 44
open_issues: 66
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 3057
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるベンチマーク結果、タスク単価、WASMプラグイン、多モデルスケジューリング、障害時の自動切替は、添付READMEでは確認できない。投稿者はベンチマークをメーカー自測値としているが、条件や結果は未検証。READMEはソフトウェアを実験的と説明している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2133719546112651431"]
fetched_at: "2026-12-24T20:48:42.496339+00:00"
---

# Sakana Code

## 出来ること

- 公式READMEは、拡張性を備えたオープンソースのコーディングAgentで、`sakana` CLIと` sakanacode-core` Rustライブラリを含むと説明している。対話型CLI、ヘッドレス実行、権限設定、設定方法のユーザーガイドを案内している。投稿にあるベンチマーク値や追加機能はREADMEから確認できていない。

## 目的・背景

- Sakana AI K.K.による実験的ソフトウェア。READMEによると機能は変更される場合があり、サポート応答時間や固定のリリース予定は保証されない。

## 依存関係

- 公式インストーラーには`curl`、`tar`、`gzip`、`mktemp`、および`sha256sum`または`shasum`が必要。公式バイナリは依存ソフトウェアのライセンスを` sakana show-third-party-licenses`で表示できるとREADMEにある。

## 実行条件

- README記載の公式CLIリリース対象はmacOSとLinux。利用開始時は` sakana login`でサインインし、ヘッドレス環境では` sakana login --manual`にAPIキーを貼り付けるか、`SAKANA_API_KEY`を設定してログイン手順を省略できる。Linuxではカーネル6.2以降のLandlockでサンドボックスを強制でき、bubblewrapは利用可能な場合に追加保護として使われる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの公式インストール例は`curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh`。インストール後に` sakana login`、続けて` sakana`を実行する。Rust環境からは`cargo install sakanacode`の方法も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
