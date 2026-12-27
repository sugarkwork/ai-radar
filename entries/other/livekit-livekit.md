---
name: "LiveKit"
genre: "other"
url: "https://github.com/livekit/livekit"
repo: "livekit/livekit"
license: "Apache-2.0"
stars: 22892
language: "Go"
created: "2020-09-30"
updated: "2026-12-27"
forks: 2721
open_issues: 267
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 21514
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/swapnil_1_618/status/2131314825640779867"]
fetched_at: "2026-12-27T19:32:05.460498+00:00"
---

# LiveKit

## 出来ること

- 人、デバイス、AIエージェント間でリアルタイムの音声・映像・データを中継するWebRTC SFUサーバー。READMEには、UDP/TCP/TURN、simulcast、選択的購読、E2E暗号化、SVC（VP9・AV1）、データトラック、SIP電話連携、Webhook、分散・マルチリージョン対応が挙げられている。これらはREADMEに記載された機能で、個別環境での動作を独立検証したものではない。

## 目的・背景

- リアルタイムの音声・映像・データを人、デバイス、AIモデル間で運ぶためのオープンソース基盤。READMEによると、サーバーはGo製でPion WebRTCを利用する。

## 依存関係

- READMEではサーバーの実装にGoとPion WebRTCを使用すると説明されている。

## 実行条件

- READMEはmacOSでHomebrew、Linuxでインストールスクリプト、WindowsでGitHub Releasesからの入手を案内。開発モードは `livekit-server --dev` で起動でき、プレースホルダーのAPIキーとシークレットを使う。本番環境の設定は公式デプロイ資料を参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開発モード手順は、LiveKit Serverを導入して `livekit-server --dev` を実行すること。接続にはアクセストークンが必要で、READMEには `lk token create --api-key devkey --api-secret secret --join --room my-first-room --identity user1 --valid-for 24h` の例がある。

## 変更履歴

- 2026-12-27: 初回登録
