---
name: "Hermes One (Hermes Desktop)"
genre: "agent-framework"
url: "https://github.com/fathah/hermes-desktop"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は簡中・英語・日本語対応と述べるが、READMEはUIについて英語ロケールを明記し、追加翻訳はコミュニティ向けとしている。日本語UI対応は確定できない。 投稿は簡中・英語・日本語対応を示唆するが、READMEが明記するUIロケールは英語。日本語READMEへのリンクはUIの日本語対応を証明しない。開発中で機能変更や不具合の可能性がある。Windows版は未署名、Fedora RPMはGPG未署名。"
repo: "fathah/hermes-desktop"
stars: 14703
forks: 1648
open_issues: 318
size_kb: 44181
language: "TypeScript"
created: "2026-04-02"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134499119955648857"]
fetched_at: "2026-12-21T10:20:55.332654+00:00"
---

# Hermes One (Hermes Desktop)

## 出来ること

- Hermes Agentの導入・設定・チャットをGUIで操作する。READMEによれば、ストリーミング表示、セッション検索、プロファイル切替、モデル設定、メモリ編集、タスク予約、メッセージング接続を備える。ローカルとリモートのバックエンドを選べる。

## 目的・背景

- コミュニティが保守するデスクトップアプリ。CLIでの導入、プロバイダー設定、日常操作を一つの画面にまとめることを目的とする。

## 依存関係

- Hermesの公式インストールスクリプトを利用する。更新機能にはelectron-updaterを使用。開発用の依存関係はソースチェックアウト内でnpm installにより導入する。

## 実行条件

- ローカル接続先は127.0.0.1:8642。リモート接続にはHermes APIサーバーのURLとAPIキーが必要。Windowsのインストーラーは未署名。Fedora RPMは自動更新非対応で、新しいRPMを再インストールする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- hermesone.orgまたはGitHub ReleasesからOSに合う配布物を取得してインストールする。初回起動時の案内に従ってHermesとプロバイダーを設定する。npm install hermes-desktopはデスクトップアプリの導入方法として非対応。

## 変更履歴

- 2026-12-22: 初回登録
