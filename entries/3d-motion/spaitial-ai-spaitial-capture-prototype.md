---
name: "Capture Prototype"
genre: "3d-motion"
url: "https://github.com/spaitial-ai/spaitial-capture-prototype"
repo: "spaitial-ai/spaitial-capture-prototype"
license: "MIT-0"
stars: 14
language: "Swift"
created: "2026-11-05"
updated: "2026-11-10"
forks: 2
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 280
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/tokufxug/status/2120347428515979734"]
fetched_at: "2026-12-01T03:42:48.098874+00:00"
---

# Capture Prototype

## 出来ること

- ARKitで空間をスキャンし、姿勢情報と撮影時刻を持つJPEGキーフレーム、フレームごとのカメラ姿勢とキャリブレーションを含むEcho-3用capture bundleを作成します。保存したスキャンを契約形式に照らして検証し、共有シートまたはFilesアプリ経由でZIPとして書き出せます。Core構成はテキスト案内と壁・天井・床の撮影ガイドを備え、Full構成はこれにLiDARのカバレッジ表示や点群プレビューなどを加えます。READMEの説明に基づく機能概要で、独立した実機検証ではありません。

## 目的・背景

- 独自の撮影アプリを作る際の参照実装として提供されています。READMEによると、スキャンは端末内に保存され、アプリからネットワーク送信や投稿は行いません。Echo-3への送信はこのアプリの機能ではなく、バックエンド側で行う設計です。

## 依存関係

- iOSアプリはARKitを使用します。Full構成のメッシュ・カバレッジ機能にはLiDAR搭載のiPhoneまたはiPadが必要です。bundle検証ツールはNode.js環境でnpm installとnpx tsxを使う手順が示されています。

## 実行条件

- README記載の要件はmacOS、Xcode 26、XcodeGen、iOS 18以降を実行するiPhoneまたはiPadです。端末の広角カメラがARKitの1920×1440ビデオ形式に対応している必要があります。シミュレーターではユニットテストを実行できますが、スキャンはできません。Full構成のメッシュ・カバレッジにはLiDARが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、HomebrewでXcodeGenをインストールし、iosディレクトリでxcodegen generateを実行してXcodeプロジェクトを開くことです。XcodeでCapturePrototypeまたはCapturePrototypeFullスキームと署名チームを選び、対応する実機で実行します。スキャン後はアプリの「Export bundle as zip」またはFilesアプリから書き出せます。

## 変更履歴

- 2026-12-04: 初回登録
