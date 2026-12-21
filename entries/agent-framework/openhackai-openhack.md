---
name: "OpenHack"
genre: "agent-framework"
url: "https://github.com/openhackai/OpenHack"
repo: "openhackai/OpenHack"
license: "AGPL-3.0"
language: "TypeScript"
stars: 3189
forks: 566
open_issues: 57
size_kb: 12647
created: "2026-05-23"
updated: "2026-12-20"
archived: false
commits_30d: 28
commits_90d: 31
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134808689936674832"]
fetched_at: "2026-12-21T06:00:51.043653+00:00"
---

# OpenHack

## 出来ること

- 公式READMEによると、OpenHackはローカルで動くAIセキュリティスキャナーです。ソーススキャンではコードベースを調査し、候補となる指摘の証拠を評価します。ペンテストでは、許可を得た稼働中WebアプリをDockerサンドボックスからテストし、別エージェントによる指摘の再現とPoCの作成・実行を行うと説明されています。スキャン履歴、指摘、メモ、設定はローカルのワークスペースに保存され、レビューに必要なソース抜粋やリクエストは選択したAIプロバイダーに送られます。これらはREADMEの説明であり、ここでは実機での効果を独立検証していません。

## 目的・背景

- READMEでは、ソースコードのレビューと、許可を得たWebアプリのペンテストを、ブラウザーのダッシュボードまたはターミナルから行うツールとして紹介されています。利用にはAIプロバイダーが必要です。

## 依存関係

- スタンドアロン版にはBunランタイム、ダッシュボード資産、ペンテストエンジンが含まれ、別途Bun、Node.js、Python、パッケージの導入は不要とREADMEにあります。ペンテストにはDockerが必要です。Linux版はglibc向けで、Alpine/muslは非対応と記載されています。

## 実行条件

- README記載のv2.1.1はmacOSとLinux向けで、Windows版の配布は署名準備が整うまで延期されています。macOS/Linuxでは公式インストーラーを使うか、OSとプロセッサに合ったGitHub Releasesのアーカイブを選んで導入できます。スキャンにはAIプロバイダーが必要です。APIキーを使う方法のほか、公式Codex CLIまたはClaude Code CLIのログインを利用できます。ペンテストはOpenAI、Morph、またはOpenAI互換エンドポイントが必要で、Codex/Claude Codeのサブスクリプションではまだ実行できないとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/LinuxではREADME記載のコマンドでインストールし、`openhack` を起動します。初回セットアップでAIプロバイダーとモデルを選び、スキャン対象のプロジェクトを指定してスキャンを開始します。APIキーはSettingsで設定するか、例として `OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`MORPH_API_KEY` を環境変数に設定し、`openhack scan /path/to/project --openai`、`--anthropic`、または `--provider morph` を実行する手順がREADMEにあります。ペンテスト対象は利用許可を得たWebアプリに限るとREADMEに記載されています。

## 変更履歴

- 2026-12-21: 初回登録
