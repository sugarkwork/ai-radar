---
name: "Ovis"
genre: "coding-agent"
url: "https://github.com/ovis-sh/ovis"
repo: "ovis-sh/ovis"
license: "MIT"
language: "TypeScript"
archived: false
stars: 2491
forks: 384
open_issues: 215
size_kb: 246101
created: "2026-09-17"
updated: "2026-12-26"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136551564097847699"]
fetched_at: "2026-12-26T03:36:52.063007+00:00"
---

# Ovis

## 出来ること

- PC上で実行中のClaude Code、Codexなどのエージェントと、スマートフォンやブラウザーからチャット形式でやり取りできます。コマンドや編集内容をターン単位でまとめ、承認や質問をカードで表示し、アプリを閉じていてもプッシュ通知を受け取れるとREADMEに記載されています。

## 目的・背景

- エージェントが動くコンピューターと、スマートフォンまたはブラウザーをつなぎ、外出先などからエージェントに応答できるようにするツールです。READMEによるとherdr上に構築され、herdrと同じライブ端末を表示できます。

## 依存関係

- READMEはherdrを基盤として挙げています。初回インストール時のランタイム選択はOSや既存のherdr／herdr-coreの状態により異なります。

## 実行条件

- README記載の導入手順は、LinuxまたはmacOSではシェル、WindowsではPowerShellを使います。コンピューターは起動して到達可能な状態である必要があります。接続にはOvis relay、Tailscale、VPN、SSHトンネルなどが使えます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、LinuxまたはmacOSで `curl -fsSL https://ovis.sh/install.sh | sh`、Windowsで `irm https://ovis.sh/install.ps1 | iex` を実行してインストールします。その後、PCでは開かれた画面を使い、スマートフォンではアプリからPCへ接続します。コマンド実行前にREADMEおよびインストールスクリプトの内容と実行条件を確認してください。

## 変更履歴

- 2026-12-26: 初回登録
