---
name: "Luvus"
genre: "coding-agent"
url: "https://github.com/RizRiyz/luvus"
repo: "RizRiyz/luvus"
license: "Apache-2.0"
stars: 1039
language: "Rust"
created: "2026-06-22"
updated: "2026-12-28"
forks: 70
open_issues: 50
commits_30d: 34
commit_cadence: "daily"
commits_90d: 97
size_kb: 56506
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130983112180191403"]
fetched_at: "2026-12-28T01:41:09.311026+00:00"
---

# Luvus

## 出来ること

- 対応エージェントをサイドバーで稼働中・入力待ち・完了・待機中として表示し、セッション名、トークン、コスト、コンテキスト使用量を確認できます。複数のエージェントやシェルをペインで並べ、ペイン・タブ・名前付きセッションを操作できます。Claude、Grok、Codex、Pi、OMPのセッションは文脈を保ったフォークに対応するとREADMEに記載。Git連携のファイルツリー、ステージ済み・未ステージ変更の差分レビュー、ブランチ・コミット・PR等の表示もあります。言語は9種で、日本語を含みます。

## 目的・背景

- 複数のAIコーディングエージェントとシェルを同じターミナルで扱い、どのエージェントが対応を必要としているか把握できるようにするツールです。READMEは、バックグラウンドサーバーによりターミナルから離れても作業を継続し、再起動後にレイアウトと対応エージェントの会話を復元すると説明しています。

## 依存関係

- クイックスタートでは対象プロジェクトのディレクトリで `luvus` を起動します。READMEは `luvus doctor` で git、gh、ssh のセットアップ確認ができると記載しています。エージェントを使うには各エージェントをペイン内で起動します。個別エージェントの導入条件や依存バージョンは、提供されたREADME本文では確認できません。

## 実行条件

- READMEに記載された対応OSはmacOS、Linux、FreeBSD、Windowsです。macOS・Linux・FreeBSD向けのシェルインストール、Homebrew、Nix、およびWindows PowerShell向けのインストール方法が示されています。各リリースには `.deb` と `.rpm` パッケージもあると記載。WindowsではPowerShellからインストーラーを実行する手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトへ移動して `luvus` を実行します。ペインを分割し、ペイン内で `claude`、`codex`、`copilot` などのエージェントを起動すると、AGENTSサイドバーに状態が表示されます。`Ctrl+Space` の後に `v` または `s` でペインを分割し、`Ctrl+Space` の後に `q` でデタッチできます。READMEはmacOSで `Ctrl+Space` が入力ソース切り替えに使われている場合、システム設定でそのショートカットを無効にするよう案内しています。

## 変更履歴

- 2026-12-28: 初回登録
