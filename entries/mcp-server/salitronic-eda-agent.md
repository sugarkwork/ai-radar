---
name: "eda-agent"
genre: "mcp-server"
url: "https://github.com/salitronic/eda-agent"
flags: ["unverified"]
risk_notes: "READMEは実験的なソフトウェアと説明し、全ツールが十分にテストされているわけではなく、一部ツールがAltium DelphiScriptエンジンをクラッシュさせる可能性を挙げています。未バックアップの設計での使用に注意を促しています。添付READMEは途中までのため、後半の依存関係・実行条件・ライセンス詳細は確認できていません。"
repo: "salitronic/eda-agent"
stars: 540
forks: 126
open_issues: 4
size_kb: 14495
language: "Python"
created: "2026-04-16"
updated: "2026-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131750375191716311"]
fetched_at: "2026-12-27T08:42:43.139356+00:00"
---

# eda-agent

## 出来ること

- MCP互換クライアントから、起動時に選択したAltium Designer、KiCad、EasyEDA Proのバックエンドを操作するMCPサーバー。Altiumでは回路図、PCB、ライブラリ、プロジェクト、設計支援を扱う約650のツールを提供するとREADMEにあります。開いている設計を読み取り、対話中にその場で変更できます。

## 目的・背景

- プロジェクトを一括で開いてスクリプトを実行して終了する方式ではなく、EDAアプリを開いた状態で継続接続し、設計レビューや編集、BOM問い合わせなどを行う目的とREADMEは説明しています。

## 依存関係

- README冒頭では、Pythonで起動するMCPサーバーと、Altium内で動くDelphiScriptポーリングループ、ファイルベースIPCによる連携を説明しています。

## 実行条件

- READMEに記載されたAltiumバックエンドの仕組みでは、Altium Designerを起動して設計を開いた状態で、MCPクライアントからサーバーを起動し接続します。バックエンドは起動時に選択します。KiCadおよびEasyEDA Proの詳細な実行条件は、確認できたREADME範囲に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要に沿った最小の流れは、対象のEDAアプリで設計を開き、利用するバックエンドを選んでMCPサーバーをMCPクライアントから起動し、接続後に設計の読み取りや操作を依頼することです。具体的なインストール・設定コマンドは確認できたREADME範囲にありません。

## 変更履歴

- 2026-12-27: 初回登録
