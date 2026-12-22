---
name: "ClawPanel"
genre: "agent-framework"
url: "https://github.com/qingchencloud/clawpanel"
repo: "qingchencloud/clawpanel"
license: "unknown"
stars: 2926
language: "JavaScript"
created: "2026-02-26"
updated: "2026-12-16"
forks: 364
open_issues: 128
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 100
size_kb: 106978
archived: false
flags: ["unverified"]
risk_notes: "READMEにはmacOSアプリが未署名でOSにブロックされる場合の解除手順が記載されています。実行前に配布元とファイルを確認してください。手順の実用性・再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135223849826300078"]
fetched_at: "2026-12-22T17:30:23.450160+00:00"
---

# ClawPanel

## 出来ること

- 公式READMEは、OpenClaw、Hermes Agent、DeepSeek Harness、OpenCode、実験版Piに対応する可視化管理パネルと説明しています。内蔵AIアシスタントによるインストール、設定診断、問題の調査・修正を案内しています。README記載の機能説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEでは、複数のAI Agentフレームワークを一つのパネルから管理する用途を説明しています。会話、メッセージ、実行状態、ツール呼び出しの確認や、Notes・User Profile・Soulの編集などを紹介しています。

## 依存関係

- READMEのWeb版開発・サーバー運用に関する記載では、基本WebバックエンドにNode.js 18以上が必要とされています。完全なエンジン構成にはNode.js 24.16.0以上（24.x）が推奨されています。Docker例ではNode.js 24.16.0 slim、Git、npmを使用します。

## 実行条件

- READMEはWindows、macOS、Linux向けのデスクトップ配布形式を案内しています。LinuxサーバーではWeb版をブラウザーから利用でき、基本バックエンドの条件としてNode.js 18以上を記載しています。 macOSの初回起動では未署名アプリがOSにブロックされる場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: README自体には日本語版READMEへのリンクがある。Agent機能の日本語入出力対応については、このREADME記載からは確認できない。（出典: https://github.com/qingchencloud/clawpanel）

## 最短手順

- LinuxサーバーのWeb版はREADME記載のデプロイスクリプトを実行します: `curl -fsSL https://raw.githubusercontent.com/qingchencloud/clawpanel/main/scripts/linux-deploy.sh | bash`。macOSではDMGを開き、ClawPanelを「アプリケーション」へ移してから起動します。READMEには未署名アプリの隔離属性を解除するコマンドとして `sudo xattr -rd com.apple.quarantine /Applications/ClawPanel.app` も掲載されています。Dockerの例はポート1420を公開し、GitHubからリポジトリを取得して依存関係を導入・ビルドし、`npm run serve` を実行します。これらは公式READMEに掲載された手順で、実行・再現確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録
