---
name: "iReloc"
genre: "other"
url: "https://github.com/copymuse/iReloc"
repo: "copymuse/iReloc"
license: "AGPL-3.0"
stars: 1607
language: "Swift"
created: "2026-12-02"
updated: "2026-12-10"
forks: 307
open_issues: 13
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3620
archived: false
flags: ["unverified"]
risk_notes: "実機での動作、効果、互換性はREADMEにある作者の説明で、独立検証は未確認です。READMEは開発・デバッグ・技術研究用途に限定すると記載しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131380488405213523"]
fetched_at: "2026-12-27T16:50:45.499254+00:00"
---

# iReloc

## 出来ること

- READMEでは、iPhone・iPad向けの本機仮想外設による位置シミュレーションとして、地図上の地点指定、座標入力、ルート作成・手描き・GPX入出力、速度設定付きの移動、360度仮想ジョイスティック、ショートカット自動化を説明しています。

## 目的・背景

- READMEによると、iRelocはiPhone・iPad上でCoreAccessoriesの仮想外設接続とiAP2端点を使い、MFi-v3認証後にNMEA-0183データを送る位置シミュレーションツールです。作者は開発・デバッグ・技術研究用途に限定すると記載しています。

## 依存関係

- ソースから構築する場合、READMEはmacOS、Xcode、XcodeGen、および利用者が用意する有効なMFi-v3認証情報を挙げています。認証情報は指定されたローカルパスに置く手順です。

## 実行条件

- READMEはiOS 16.0以降のiPhoneとiPadOS 16.0以降のiPadを対応対象として記載し、署名してインストールする手順を案内しています。位置情報サービスのキャッシュ更新が必要な場合は、アプリの案内に従って位置情報サービスを一度切り替える手順を説明しています。

対応言語: READMEはアプリの言語として簡体字中国語、繁体字中国語、英語、日本語、韓国語、アラビア語の6言語を記載しています。（出典: https://github.com/copymuse/iReloc）
日本語対応: READMEはアプリの表示言語として日本語を含む6言語を記載しています。機能ごとの入力・出力言語条件はREADMEから確認できません。（出典: https://github.com/copymuse/iReloc）

## 最短手順

- READMEの使用手順では、アプリの「定位」画面で地図・住所検索・座標入力から地点を選び、「開始定位」を押します。必要に応じて「一鍵刷新定位服務」の案内に従い、位置情報サービスを7秒間オフにして再度オンにします。停止時は「停止并恢复」を使います。遠距離で位置が戻る場合の任意対処として、飛行機モードとWi-Fiオフ、またはREADME掲載のプロキシ拒否ルールを案内しています。

## 変更履歴

- 2026-12-27: 初回登録
