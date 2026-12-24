---
name: "pir — Pi Remote Session"
genre: "coding-agent"
url: "https://github.com/tavon-ai/pi-remote-session"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、利用・再配布条件は不明。ブラウザーとCLIから同時に実行すると競合し、既に実行されたツールがファイルを変更した状態でCLIが停止する場合がある。 GitHub APIでライセンスを確認できていません。"
repo: "tavon-ai/pi-remote-session"
stars: 0
forks: 0
open_issues: 1
size_kb: 191
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136110030235779546"]
fetched_at: "2026-12-24T18:49:22.304753+00:00"
---

# pir — Pi Remote Session

## 出来ること

- 既存のPi CLIを拡張してRoamのネイティブセッションを使い、ローカルで実行したターンのtranscriptをRoamに保存する。ローカル側のツール、ファイル、モデル設定はそのまま使う。Roamから始めたターンはRoam側のツールとファイルを使う。通常の`pi`の動作は変更しない。

## 目的・背景

- ローカルのPi環境を維持しながら、セッション履歴をRoamに置き、CLI終了後にブラウザーで確認・継続したり、後でCLIに再開したりする用途。

## 依存関係

- stock Piのインストールと`pi`のPATH設定、Node.js 26.15.1以降、Roamサーバー所有者としてのSSH鍵アクセスが必要。Roamサーバーには、インストール済みパッケージの`roam/`ディレクトリからworker pluginを別途インストールする。

## 実行条件

- ローカルプロジェクトディレクトリで`pir --ssh <RoamサーバーのSSH接続先>`を実行する。`--ssh`を省略する場合は`PI_REMOTE_SSH`をシェル設定に追加する。最初のプロンプトでRoamセッションを作成する。ブラウザーから続ける前に「Saved on Roam」を待って`pir`を終了する。CLIで再開する場合は同じサーバーに接続し、作業ディレクトリからプロンプト送信前に`/roam-resume`または`/roam-resume <session-id-or-url>`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. stock Piを導入し、`pi`をPATHに通す。2. `npm install -g @tavon-ai/pir`を実行する。3. インストール済みパッケージの`roam/`からRoamサーバーにworker pluginを導入する。4. `pir --ssh <ユーザー>@<Roamサーバー>`をローカルプロジェクトで実行し、プロンプトを送る。Roamで続ける場合は保存完了を待ってCLIを終了する。CLIに戻す場合は`/roam-resume`でセッションを選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
