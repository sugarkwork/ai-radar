---
name: "微信秒回 Muse"
genre: "coding-agent"
url: "https://github.com/z7b2h5/muse-wechat-fast-reply"
repo: "z7b2h5/muse-wechat-fast-reply"
license: "MIT"
stars: 12
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 255
archived: false
flags: ["unverified"]
risk_notes: "35秒長ポーリング、温存窗口での応答速度、約1時間での復旧などはREADMEの作者による記述で、独立した実機検証は確認できていません。README内には144件の単体テスト実行方法がありますが、テスト結果の独立確認はしていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136289567598862755"]
fetched_at: "2026-12-26T05:18:56.617956+00:00"
---

# 微信秒回 Muse

## 出来ること

- Museを微信の私聊に接続し、受信メッセージをAgentへ渡して返信するためのブリッジです。READMEでは、35秒の長ポーリング、受信時の入力中表示、返信後180秒の待機、連続メッセージの統合、長い処理の受付返信などを実装内容として説明しています。これらの速度・動作に関する記述は作者の説明で、独立検証済みではありません。

## 目的・背景

- READMEによると、Museに微信の入口を追加し、クラウドAgentの各メッセージごとの起動待ちを抑えることを目的としています。構成は微信私聊からwxb fetch、adapter.py、Hookで起動するworker agentを経て返信する流れです。

## 依存関係

- READMEにはNode.js 18以上とPython 3が必要とあります。adapter.pyはPython標準ライブラリを使用すると説明されています。

## 実行条件

- README記載の手動手順では、.env.exampleを.envへコピーしてパスを設定し、node src/cli/index.js login --json --maxPolls 300 --pollIntervalMs 1000で扫码ログインした後、python3 adapter.py serveで常駐起動します。Hookからworkerを起動する構成も必要です。ログイン資格情報はstate/に保存されるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「手動部署」からAGENT-DEPLOY.mdを参照して設定します。掲載された起動例は、設定後に node src/cli/index.js login --json --maxPolls 300 --pollIntervalMs 1000 を実行して扫码ログインし、続いて python3 adapter.py serve を起動する手順です。

## 変更履歴

- 2026-12-26: 初回登録
