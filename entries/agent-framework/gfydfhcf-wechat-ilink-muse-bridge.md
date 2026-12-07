---
name: "wechat-ilink-muse-bridge"
genre: "agent-framework"
url: "https://github.com/gfydfhcf/wechat-ilink-muse-bridge"
repo: "gfydfhcf/wechat-ilink-muse-bridge"
license: "MIT"
language: "Python"
created: "2026-10-20"
updated: "2026-11-23"
forks: 87
open_issues: 6
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 73
size_kb: 1364
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・運用上の効果はリポジトリ作者の説明であり、この審査では独立に動作確認していない。README記載のMuse hookの「本番利用」や実測結果も作者の報告として扱う。投稿文の「腾讯官方 iLink 协议」等はREADMEにもあるが、外部の腾讯公式資料との照合はしていない。"
stars: 537
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/fhwofjow51260/status/2120852143544369242"]
fetched_at: "2026-12-07T05:40:06.809154+00:00"
---

# wechat-ilink-muse-bridge

## 出来ること

- 公式READMEによると、Museを微信に接続し、iLink経由でメッセージを送受信するクライアントと長輪詢ドライバーを提供する。連続メッセージを送信前に再確認してまとめる処理、画像・ファイル・動画の送受信、入力中表示、主动推送、メディアのRange再開ダウンロード、送受信重複の抑制、送信者の白名单管理などを説明している。これらはREADMEに記載された機能・説明であり、独立実測ではない。

## 目的・背景

- READMEでは、iLinkクライアントを単独利用できる形で提供し、独立daemonとMuse hookの2種類の長輪詢接続方法を用意すると説明している。daemonは最小実装の例で、処理完了前のクラッシュ等で同じメッセージを再配信する可能性があるため、本番向けの信頼性が必要な場合はhookを使うよう記載されている。

## 依存関係

- READMEが示すPython依存関係はrequirements.txtだが、その内容は添付資料に含まれていないため、具体的なパッケージは不明。Dockerを使う場合はdocker composeの手順が記載されている。

## 実行条件

- README記載の前提はPython 3.10以上。微信でQRコードを読み取りログインし、10分の主人バインド期間中に最初のメッセージを送る手順がある。データは既定で./data/に保存され、ILINK_DATA_DIRで変更できる。Muse hook利用にはMuse実行環境が必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの独立daemonの最短例：1) `pip install -r requirements.txt` 2) `python3 ilink.py qrcode` でQRコードを用意し、`python3 ilink.py login <qrcode-id>` でログイン 3) `python3 ilink.py bind` を実行し、10分以内に微信からメッセージを送って主人をバインド 4) `python3 daemon.py --echo` で長輪詢を開始。READMEにはMuseにリポジトリURLを渡すデプロイ手順もある。

## 変更履歴

- 2026-12-07: 初回登録
