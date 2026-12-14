---
name: "DroidPod"
genre: "mcp-server"
url: "https://github.com/HyunSeob/droidpod"
repo: "HyunSeob/droidpod"
flags: ["unverified"]
risk_notes: "READMEによると早期リリースで、端末テストはAndroid 17搭載のPOCO X3 Pro 1台のみです。他の端末での動作や再現性は未確認です。"
stars: 221
forks: 40
open_issues: 9
size_kb: 4164
language: "Java"
created: "2026-12-10"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 66
commits_90d: 66
commit_cadence: "daily"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:03:04.066965+00:00"
---

# DroidPod

## 出来ること

- 公式READMEでは、予備のAndroid端末をリモートMCPサーバーにし、エージェントからネイティブアプリを開く、画面を読む、通知に返信する、といった操作を行う用途が説明されています。通知Webhookで選択したアプリの通知を指定先へ転送する機能も記載されています。これらはREADMEの説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEによると、MCPサーバーをAndroidアプリ内で動かし、PCを接続せずにWi-Fi経由でエージェントから端末へ接続する設計です。接続にはHTTPS、MCP、OAuthを使うと説明されています。

## 依存関係

- README記載のQuick startでは、Android 9以上のarm64端末、Tailscaleアカウント、Streamable HTTPとOAuthに対応するクライアントが必要です。操作権限に応じて、通知アクセスとAccessibilityの許可も求められます。

## 実行条件

- READMEは、予備のAndroid端末を使い、通知アクセスとAccessibilityを許可し、DroidPodをバッテリー最適化の対象外にする手順を案内しています。TailscaleにサインインしてMagicDNSとHTTPS証明書を有効にし、端末がtailnet外のクラウド接続を受ける場合はPublic Funnelも有効にします。tailnet内のクライアントだけで使う場合はTailnet Onlyを選べると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに基づく手順：1) Android端末にAPKをインストール。2) アプリの案内に従って通知、Accessibility、通知アクセスを許可し、バッテリー最適化を解除。3) Tailscaleにサインインし、MagicDNSとHTTPS証明書を有効化。必要な接続範囲に応じてPublic FunnelまたはTailnet Onlyを設定し、LIVEを待つ。4) クライアントへ端末のMCP URLを登録し、DroidPodの同一HTTPSホスト上にある同意ページで6桁コードを入力する。READMEはペアリングコードをチャットへ貼らないよう案内しています。5) エージェントからphone_statusを呼び出して接続を確認する。

## 変更履歴

- 2026-12-14: 初回登録
