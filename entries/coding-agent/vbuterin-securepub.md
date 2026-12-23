---
name: "securepub"
genre: "coding-agent"
url: "https://github.com/vbuterin/securepub"
repo: "vbuterin/securepub"
license: "unknown"
stars: 7
language: "Python"
created: "2026-10-22"
updated: "2026-10-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 70
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスを確認できず、配布物の利用条件は不明です。記載された手順や安全性は独立に検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135612149653541046"]
fetched_at: "2026-12-23T15:04:16.653828+00:00"
---

# securepub

## 出来ること

- 公式READMEによると、securepubはコミット済み履歴を隔離環境からエクスポートし、ホストのSSH認証で公開するための承認ゲートです。承認画面にはコミット数、ブランチ、リポジトリ、変更ファイル名が表示され、`V`でdiffを確認し、`Y`または`yes`で承認します。

## 目的・背景

- READMEは、開発チェックアウトと`.git`を信頼できないものとして扱い、ホスト上で無防備にGitを実行しない境界を説明しています。公開操作の承認はホスト端末で行い、ゲスト側から制御させない設計です。これはREADMEの説明であり、独立した安全性評価ではありません。

## 依存関係

- READMEでは、ディレクトリモードの主経路に専用Monkeybox microVM（KVMが必要）を使い、起動またはエクスポートに失敗した場合は、ホストカーネルを共有するBubblewrapへの再試行を端末で明示的に許可できるとしています。実行ファイルはNixパッケージで固定されると記載されています。

## 実行条件

- READMEの前提では、公開時に信頼できるインストール済みsecurepubを使い、ホスト側のPython、Git、OpenSSHとホストユーザーを信頼します。microVM経路ではKVMが必要です。Bubblewrap経路はホストカーネルを共有します。公開できるのはコミットのみで、未追跡・変更中ファイルは警告対象となり、自動ステージやコミットは行いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの明示的bundle手順では、まず公開したい変更を開発サンドボックス内でコミットし、完全なブランチ履歴をbundleにします（既存オブジェクトを必要とする`base..main`形式は初期betaでは拒否）。例: `git bundle create /path/to/exchange/proposal.bundle main`。次に信頼できるインストール版で`securepub /path/to/exchange/proposal.bundle --source main --repo vbuterin/securepub --branch beta/first-test --inspect`を実行し、ローカル検証結果を確認します。公開する場合は`--inspect`を外して再実行し、表示されたコミット・宛先・変更ファイルを確認して明示的に承認します。これはREADME記載の手順で、実用性・再現性は未確認です。

## 変更履歴

- 2026-12-23: 初回登録
