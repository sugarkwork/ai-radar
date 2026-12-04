---
name: "Claude Cage"
genre: "coding-agent"
url: "https://github.com/Lee-xeo/Claude-Cage"
repo: "Lee-xeo/Claude-Cage"
license: "MIT"
stars: 9252
language: "Go"
created: "2026-10-31"
updated: "2026-11-28"
forks: 1061
open_issues: 154
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 70939
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2120139433479737642"]
fetched_at: "2026-11-28T22:41:11.604856+00:00"
---

# Claude Cage

## 出来ること

- READMEによると、Claude CodeやClaude DesktopをDebian 13環境で動かし、ターミナル、ブラウザー、エディターを同じワークベンチで使えます。プロジェクトフォルダーを共有し、ネットワークやプロキシを管理できます。MCPプラグインを通じたホスト機能の利用、複数Claude Codeアカウントの管理、スマートフォンからのセッション継続、Linuxサーバーへの配置も案内されています。

## 目的・背景

- READMEでは、Claudeの実行環境とホスト側を分け、権限境界やユーザー確認を設けながらローカル機能を利用することを設計方針として説明しています。ネットワーク検査は設定やサンプル証拠を示すもので、アカウント制限を防ぐ保証や完全な仮想化セキュリティ監査の代わりにはならないとしています。

## 依存関係

- 配布インストーラーにはワークベンチとプロキシコアが含まれ、事前にGo、Node.js、Docker、Clashを入れる必要はないとREADMEにあります。初回の環境作成時にはDebian 13イメージと開発ツールをダウンロードします。プロキシサービスとClaudeアカウントは別途必要です。

## 実行条件

- README記載の対応環境は、macOS 14以降（Apple SiliconまたはIntel）、Windows 10 22H2 / 11 x64、Debian 12またはUbuntu 22.04 / 24.04 x86_64です。Windows ARM64とLinux ARM64は未対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、プロジェクトページからOSに合うインストーラーを取得して起動し、アプリ内でプロキシを設定、環境を起動してプロジェクトを開き、Cageブラウザーで自分のClaudeアカウントを認証する流れです。ターミナル利用では、プロジェクトディレクトリーで `claude` を実行します。

## 変更履歴

- 2026-12-04: 初回登録
