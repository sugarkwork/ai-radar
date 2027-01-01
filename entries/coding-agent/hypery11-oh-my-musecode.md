---
name: "oh-my-musecode"
genre: "coding-agent"
url: "https://github.com/hypery11/oh-my-musecode"
repo: "hypery11/oh-my-musecode"
license: "MIT"
stars: 2
language: "Rust"
created: "2026-09-01"
updated: "2026-09-24"
forks: 1
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3091
archived: false
flags: ["unverified"]
risk_notes: "READMEのインストール例は取得済み本文で確認しましたが、実際の導入・動作は確認していません。READMEには実行環境の例としてLinux系パスがあり、他のOSでの対応条件はこの資料だけでは確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:14:10.830083+00:00"
---

# oh-my-musecode

## 出来ること

- READMEによると、Meta Muse Code向けに35個のスキル、3個のスラッシュコマンド、8個のフック、リマインダー、MCPサーバー、テーマ3種、設定プロファイル4種をまとめ、Museのプラグイン・設定機構を通して導入するCLIです。READMEには、所有ファイルを記録する台帳、導入状態の診断、更新・削除・設定プロファイル適用などのコマンドも記載されています。

## 目的・背景

- READMEは、Museのバイナリや設定を直接無秩序に変更せず、導入した内容を記録・診断・整理できるようにするツールとして説明しています。

## 依存関係

- READMEに記載されたビルド方法はRustのCargoワークスペースを使います。導入後はMuseのプラグイン・設定機構を利用し、`omm` がホスト環境のPATHから解決できる必要があります。

## 実行条件

- READMEの例ではシェル上でインストーラーを実行する方法、またはRustでリリースビルドして配置する方法が示されています。Museが利用できる環境を前提とします。OS別の対応範囲や必要なMuseの最低バージョンは、取得済みREADME本文からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順は、リリースのインストールスクリプトを実行し、その後 `omm install` を実行する方法です。ソースからビルドする場合は、リポジトリを取得して `cargo build --release -p omm` を実行し、生成した `omm` をPATH上に配置した後、チェックアウト先を `omm install --source <checkout>` に渡します。READMEは、書き込み操作で人の関与または明示的な `--yes` を要求する仕組みも説明しています。

## 変更履歴

- 2027-01-01: 初回登録
