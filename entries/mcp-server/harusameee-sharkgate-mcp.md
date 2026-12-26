---
name: "sharkgate"
genre: "mcp-server"
url: "https://github.com/HaruSameee/sharkgate-mcp"
repo: "HaruSameee/sharkgate-mcp"
license: "Apache-2.0"
stars: 0
language: "Rust"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 81
archived: false
flags: ["unverified"]
risk_notes: "投稿はコード実行が毎回承認されると述べていますが、READMEではClaude側で「ask every time」に設定するよう推奨しており、毎回承認が強制されるとは確認できません。READMEはコード実行ツールが任意コードを実行でき、プロンプトインジェクションで呼び出しを誘導される可能性を明記しています。週500ドル分のクレジットに関する条件はREADMEから確認できません。記載の手順・機能はREADME上の説明であり、独立した実機検証はありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hrs0_0m/status/2132619583425233091"]
fetched_at: "2026-12-26T12:32:03.802341+00:00"
---

# sharkgate

## 出来ること

- READMEによると、ClaudeのカスタムリモートMCPコネクタから、ホームサーバー上のゲートウェイを経由してWindows PC上のUnity・Blender MCPツールを許可リスト方式で中継します。Blenderではシーン情報やビューポート画像の取得、設定で有効にした場合のPython実行、または登録済みスクリプトの実行を説明しています。Unityではシーンやアセット操作、設定で有効にした場合のC#実行などを説明しています。

## 目的・背景

- READMEは、Claudeのクラウドから自宅のPC上の選択したMCPツールを利用する構成を示しています。Cloudflare Tunnelを入口に使い、自宅側で受信ポートを開けずに接続する設計です。

## 依存関係

- README記載の要件は、ホームサーバーにRust stable（edition 2024）、cloudflared、Tailscale、Cloudflare管理のドメイン。Windows PCにRust、Visual Studio Build Tools（C++）、Tailscale、UnityとMCP for Unity v8以降、Blenderとblender-mcpアドオン、uvです。

## 実行条件

- READMEの手順では、ホームサーバーにゲートウェイを配置してCloudflare TunnelとOAuthを設定し、同じTailscaleネットワーク上のWindows PCでエージェントを起動します。Claude側にはカスタムコネクタとしてMCP URLと認証情報を登録します。PC側の設定で公開ツールとコード実行の有効・無効を選べます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順は、リポジトリを取得して`cargo build --release`を実行し、ホームサーバーのゲートウェイ設定・秘密情報・Cloudflare Tunnelを整え、Windows PCでエージェント設定と上流MCPの接続を行い、`sharkgate probe`でツール名と公開状態を確認してからエージェントを起動する流れです。最後にClaudeでカスタムコネクタを追加します。コード実行ツールはClaudeのコネクタ権限で毎回確認する設定をREADMEが推奨しています。

## 変更履歴

- 2026-12-26: 初回登録
