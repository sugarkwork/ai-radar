---
name: "Godot Wingman"
genre: "mcp-server"
url: "https://github.com/Godot-Wingman/godot-wingman"
flags: ["unverified"]
risk_notes: "READMEは0.xの初期開発段階であり、変更や不具合があり得ると説明している。"
repo: "Godot-Wingman/godot-wingman"
stars: 0
forks: 0
open_issues: 0
size_kb: 29798
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-29"
archived: false
license: "AGPL-3.0"
commits_30d: 94
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137836039653990469"]
fetched_at: "2026-12-29T17:44:25.723311+00:00"
---

# Godot Wingman

## 出来ること

- Godot 4の開いているエディターをAIアプリから操作するためのMCPサーバーとアドオン。READMEによると、シーンやノード、プロパティ、スクリプト、プロジェクト設定の編集に加え、ゲームの実行、キー入力やクリック、スクリーンショット、ログの確認に対応する。インスペクターのプロパティ変更はundoに対応する。

## 目的・背景

- AIアプリがGodotプロジェクトを編集するだけでなく、ゲームを実行して画面やエラーを確認できるようにする。READMEでは、ローカルMCPサーバーを起動できないAIアプリやGodot 4.4以前は対象外としている。

## 依存関係

- Godotエディター用アドオンと、stdioでローカルMCPサーバーを起動できるAIアプリを使用する。

## 実行条件

- Godot 4.5以降とWindows、macOSまたはLinuxが必要。READMEによれば無料で、アカウントは不要。C#を使う場合はGodotの.NET版が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startにあるOS別の導入手順、またはGodot Asset Storeからアドオンを導入して有効化し、パネルの「Connect AI apps」を使う。AIアプリを再起動し、プロジェクトを開くよう依頼する。ゲーム操作には、必要に応じてplayとinputのツールセットを有効化する。

## 変更履歴

- 2026-12-29: 初回登録
