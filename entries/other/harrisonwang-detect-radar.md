---
name: "DetectRadar"
genre: "other"
url: "https://github.com/harrisonwang/detect-radar"
repo: "harrisonwang/detect-radar"
license: "MIT"
stars: 144
language: "Go"
created: "2026-01-21"
updated: "2026-12-18"
forks: 15
open_issues: 0
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 13528
archived: false
flags: ["unverified"]
risk_notes: "SS–D評価の妥当性、IP分類や漏えい検出の精度、投稿にある「無料・登録不要」の現在の提供条件は独立確認していない。READMEは「Free, zero-signup」と説明している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132822935517995434"]
fetched_at: "2026-12-26T08:56:03.067193+00:00"
---

# DetectRadar

## 出来ること

- 公開READMEでは、現在の出口IPの属性（住宅ISP／データセンター等）、DNS・WebRTC・IPv6漏えい、複数宛先への分割ルーティング、ブラウザーのタイムゾーン・言語・Canvas／Audio／WebGLの整合性を調べ、SS〜Dの評価を表示すると説明されています。DNS、WebRTC、IPv6、分割ルーティングには個別のオンライン検査ページも案内されています。評価や検査の精度は独立確認していません。

## 目的・背景

- READMEは、VPNやプロキシ利用時に現在の接続で観測されるIP・DNS・WebRTC・IPv6・ブラウザー環境の不整合を確認する用途として説明しています。任意の第三者IPを調べる機能や、サービスの不正利用対策・アカウント判定を回避できる保証はないと明記しています。

## 依存関係

- READMEによると、WebクライアントはAstro 5、Svelte 5、Tailwind CSS v4、バックエンドはGoとFiberです。セルフホスト構成はDocker Compose、Nginx、CoreDNSを含むと説明されています。

## 実行条件

- オンライン検査はREADME記載の公開サービスURLから利用できます。セルフホストには公開Linuxホスト、TCP 80/443、TCP/UDP 53、UDP 3478のポート、Cloudflare DNS設定とZone DNS Edit／Zone Read権限のAPIトークンが必要とREADMEに記載されています。ローカル開発ではバックエンド用のGeoIP／ASN・ホスティングデータベースを準備する必要があります。

対応言語: README記載のサイトとガイドは英語・簡体字中国語の二言語対応。これはサイトの言語表記であり、検査機能が受け付ける自然言語の対応範囲を示すものではない。（出典: https://github.com/harrisonwang/detect-radar）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンライン利用はREADMEのLive Tool（https://detectradar.com/en/）を開いて検査します。CLIの例として `curl -s https://detectradar.com/en/`、JSON APIの例として `curl -s "https://detectradar.com/api/v1/ip?lang=en"` が掲載されています。これらはREADME記載の手順で、ここでは実行していません。

## 変更履歴

- 2026-12-26: 初回登録
