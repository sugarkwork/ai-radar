---
name: "Kestrel"
genre: "mcp-server"
url: "https://github.com/afreedy/kestrel"
repo: "afreedy/kestrel"
license: "GPL-3.0"
stars: 42
language: "Python"
created: "2026-12-20"
updated: "2026-12-22"
forks: 3
open_issues: 2
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 22749
archived: false
flags: ["unverified"]
risk_notes: "Early developer alphaで、READMEはlimited device coverageとしています。操作は既定で確認プロンプトなしに実行され、誤操作で送信・購入・削除などが起きる可能性があるとREADMEに記載されています。実機での再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135262408780440030"]
fetched_at: "2026-12-22T08:31:31.821446+00:00"
---

# Kestrel

## 出来ること

- 公式READMEによると、KestrelはApple Silicon Mac上で動くMCPサーバーで、USBまたはWi-Fiで接続したペアリング済みiPhoneの画面を読み、アプリ起動、文字入力、タップなどを行い、操作後の画面状態を確認します。画面要素の観測、操作のバッチ実行、操作結果の確認例も掲載されています。

## 目的・背景

- READMEは、開発者がローカルのエージェントから実機iPhoneを操作するためのMCPサーバーと説明しています。READMEが示すMacアプリやiPhoneコンパニオンアプリなどは将来計画として記載されています。

## 依存関係

- 公式README記載の導入条件はApple Silicon Mac、Python 3.12、Xcode Command Line Tools、Developer Modeを有効にしたiPhoneです。iPhoneをUSBで接続して信頼確認を行います。Wi-Fi接続にはFinderで「Show this iPhone when on Wi-Fi」を有効にし、両端末を同じWi-Fiに接続します。

## 実行条件

- 公式READMEの案内では、リポジトリをcloneして`./install.sh`を実行し、対話式セットアップを進めます。セットアップ後はCodex、Claude Code、Cursorまたは手動設定を選択し、クライアントを再起動してMCPツール`kestrel`を確認します。READMEはEarly developer alphaとし、対応端末が限定的で変更により動作が変わる可能性を説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のエージェント向け指示文は「Set up Kestrel for this client using https://github.com/afreedy/kestrel/blob/main/INSTALL.md\nConnect my iPhone over USB and help me verify it in Clock.」です。手動導入の場合は`git clone https://github.com/afreedy/kestrel.git`、`cd kestrel`、`./install.sh`を実行します。iPhoneの信頼・ロック解除・Developer Mode確認は利用者が行い、クライアントは新しいツールを認識するため再起動が必要な場合があります。

## 変更履歴

- 2026-12-22: 初回登録
