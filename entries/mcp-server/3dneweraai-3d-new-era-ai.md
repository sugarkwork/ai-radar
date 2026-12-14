---
name: "3D New Era AI"
genre: "mcp-server"
url: "https://github.com/3dneweraai/3d-new-era-ai"
repo: "3dneweraai/3d-new-era-ai"
license: "Apache-2.0"
stars: 397
language: "Rust"
created: "2026-09-13"
updated: "2026-12-14"
forks: 59
open_issues: 82
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 49775
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのライセンスバッジは「MIT OR Apache-2.0」と表示しますが、取得済みGitHub API情報はApache-2.0です。README抜粋でLICENSE本文を確認できず、適用ライセンスは確定できません。 READMEのライセンスバッジは「MIT OR Apache-2.0」ですが、取得済みのGitHub API情報はApache-2.0です。README抜粋でLICENSE本文を確認できず、適用ライセンスは不明です。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2121543671011242180"]
fetched_at: "2026-12-14T16:35:01.689624+00:00"
---

# 3D New Era AI

## 出来ること

- 公式READMEでは、間取りの作成、家具配置、特注家具設計、照明や動線・車椅子アクセスの確認、レンダリング、配線・配管計画、買い物リスト作成、PDF・SVG・PNG・DXF・GLB・OBJなどへの出力を説明しています。Sweet Home 3Dプロジェクトを開けるとも記載されています。アプリ内蔵のMCPサーバーを通じてAIクライアントを接続し、手作業とAIで同じプロジェクトを編集できるとREADMEは説明しています。機能と効果は作者の説明です。

## 目的・背景

- 住宅の間取りや内装をデスクトップまたはブラウザーで設計し、AIクライアントとも連携して編集するためのオープンソースエディタです。READMEは変更の取り消し、設計案の比較、複数人での共同作業も説明しています。

## 依存関係

- READMEによると、デスクトップ版とブラウザー版はアカウント不要です。ClaudeまたはChatGPTのチャットに接続する方法はメールサインインが必要とされています。

## 実行条件

- README記載の配布対象はWindows、macOS（Apple Silicon・Intel）、Linuxおよびブラウザーです。手動展開するLinux x64版はglibc 2.35以降が必要です。画面描画にはGPUを使い、対応バックエンドを環境変数で選択できます。GPU非対応の仮想マシンにはブラウザー版が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、WindowsはMicrosoft StoreまたはPowerShellで `irm https://raw.githubusercontent.com/3dneweraai/3d-new-era-ai/main/scripts/install-windows.ps1 | iex`、macOSはHomebrewまたはTerminalで `curl -fsSL https://raw.githubusercontent.com/3dneweraai/3d-new-era-ai/main/scripts/install-macos.sh | bash`、LinuxはSnap Storeまたは `sudo snap install newera` で導入します。アプリを開き、AIメニューからクライアント固有のMCP設定を確認します。チャット接続方法にはメールサインインが必要とREADMEに記載されています。

## 変更履歴

- 2026-12-14: 初回登録
