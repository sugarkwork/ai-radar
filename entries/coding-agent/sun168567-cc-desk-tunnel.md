---
name: "CC Desk Tunnel"
genre: "coding-agent"
url: "https://github.com/sun168567/cc-desk-tunnel"
repo: "sun168567/cc-desk-tunnel"
license: "Apache-2.0"
stars: 1851
language: "TypeScript"
created: "2026-10-07"
updated: "2026-12-24"
forks: 305
open_issues: 30
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10308
archived: false
flags: ["unverified"]
risk_notes: "READMEによると本プロジェクトは主にAIで作成され、個人保守で専門的なセキュリティ監査を受けていません。また、サーバーは接続中の各コンピューター上でユーザー権限の任意コマンドを実行できます。安全性や実用性は独立検証していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xGky/status/2133715114079420864"]
fetched_at: "2026-12-24T20:35:19.342238+00:00"
---

# CC Desk Tunnel

## 出来ること

- READMEでは、Claude Codeを自分のLinuxサーバーで動かし、セッションやコンテキストを集約して、Windows・macOS・Linuxの端末を実行先として接続する構成を説明しています。端末側からWSS暗号化トンネルを張り、Claude Codeが端末上のプロジェクトでファイル操作やコマンド実行を行います。GUI、ブラウザー・スマートフォン、`ccdt`端末クライアントに対応すると記載されています。

## 目的・背景

- READMEによると、複数端末でClaude Codeのセッションや記憶を共有し、プロジェクトとツールチェーンを各端末に置いたまま作業を継続するためのプロジェクトです。サーバーはClaude Codeを実行し、端末が処理の実行先になります。

## 依存関係

- READMEのクイックスタートでは、サーバーにLinuxとDockerを要求し、Docker Compose等の依存関係をインストーラーが確認すると説明しています。Claude Codeの公式CLIまたはAgent SDKを利用し、公式チャネルから導入すると記載されています。

## 実行条件

- README記載のサーバー要件は、公開IPまたはドメインを持つLinuxサーバーとDockerです。x86_64を対象とし、arm64は実験的対応です。端末はWindows 10/11 x64、macOS 13以降（Apple SiliconまたはIntel）、Linux x64で、macOS・LinuxのGUIクライアントと`ccdt`は実験的対応とされています。サーバーとクライアントは同一バージョンが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、まずサーバー上で提示された`install.sh`を実行してサーバーを導入し、表示されたサービスアドレス・証明書指紋・サービス資格情報を控えます。次にリリースページから対応するクライアントを入れ、同じバージョンのサーバーへ接続します。クライアントでClaudeアカウントにログインし、プロジェクトフォルダーを追加して利用を開始します。導入スクリプトはDocker等を確認し、リリースからサーバーパッケージを取得して検証・展開し、イメージを起動するとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録
