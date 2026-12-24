---
name: "Claude-sentry"
genre: "coding-agent"
url: "https://github.com/EmberQiu/Claude-sentry"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
repo: "EmberQiu/Claude-sentry"
stars: 11
forks: 2
open_issues: 0
size_kb: 13
language: "Shell"
created: "2026-12-23"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136033503414468702"]
fetched_at: "2026-12-24T22:19:56.395479+00:00"
---

# Claude-sentry

## 出来ること

- READMEによると、出口チェックを3層で行う。全体向けフックとプロジェクト向けフックは許可国や取得失敗を判定し、セッション開始・メッセージ送信・ツール実行前に確認する。macOSのバックグラウンドスクリプトはClaude Desktop、端末版、任意登録の専用ブラウザー起動中に4つの公開出口照会サイトを順に確認し、断網、許可外の国、IP変更を検出すると対象プロセスを閉じて通知する。

## 目的・背景

- READMEでは、家庭用MacでClaude Codeを使う際の作業開始前および作業中の出口チェックを目的としている。フックは通常のチャットやWeb版を対象とせず、バックグラウンド監視はスマートフォンアプリを対象としない。

## 依存関係

- READMEに記載された構成はシェルスクリプト、Claude Codeのフック設定、macOS LaunchAgents。バックグラウンド監視は4つの公開出口照会サイトへネットワーク接続する。追加のソフトウェア依存関係はREADMEに明記されていない。

## 実行条件

- README記載の対象環境はMac。LaunchAgentsでバックグラウンド監視を動かし、plist内のユーザー名を設定する。プロジェクトフックはプロジェクト内に配置し、既存の設定がある場合はhooksと必要な権限ルールを統合する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、全体向けフックを`~/.claude/hooks/`へコピーして実行権限を付与し、プロジェクト用の`.claude`をプロジェクトルートへ配置する。バックグラウンド監視は`~/.local/bin/`へコピーし、`--check-once`で確認後、plistのユーザー名を設定して`~/Library/LaunchAgents/`へ配置し、`launchctl bootstrap`で有効化する。通常の通信状態や切断時の確認例もREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
