---
name: "BeanMic"
genre: "other"
url: "https://github.com/forrestchang/beanmic"
flags: ["unverified"]
risk_notes: "READMEの機能・効果の説明は作者による記述です。READMEにはApple Silicon・ファームウェア04.92でのテスト記載がありますが、ここでは実用性や再現性を独立に確認していません。"
repo: "forrestchang/beanmic"
stars: 80
forks: 9
open_issues: 5
size_kb: 1250
language: "Swift"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135355093004464307"]
fetched_at: "2026-12-23T01:31:04.317957+00:00"
---

# BeanMic

## 出来ること

- 公式READMEによると、Anker soundcore Work（D3200／Feishu AI Recording Bean）の暗号化BLEライブ音声ストリームをデコードし、BlackHole 2chへ送るmacOSメニューバーアプリです。READMEは、BlackHole 2chを音声入力として選ぶことで、音声入力アプリやmacOSアプリで利用できると説明しています。また、常時マイクモードと、本体ボタンをキーボードショートカットに割り当てるモードを記載しています。これらはREADMEにある作者の説明です。

## 目的・背景

- READMEは、MacBookをクラムシェルモードにすると内蔵マイクが切断されること、およびD3200が標準のmacOS音声入力デバイスとして認識されないことを背景として挙げています。BeanMicはD3200のライブ音声を仮想音声入力へ橋渡しするものとして説明されています。

## 依存関係

- 公式README記載の前提は、macOS 14以降（Apple Silicon推奨）、XcodeまたはSwiftツールチェーン、BlackHole 2chです。READMEは純SwiftでAppleのCoreBluetooth、CryptoKit、AudioToolbox、AVFoundation、CoreAudioを使うとしています。

## 実行条件

- READMEにはApple Silicon搭載Macとファームウェア04.92でテストしたとの記載があります。ファームウェア05.00など認証が必要な版では、外部で取得したd3200-auth.jsonを指定の場所に置く手順が記載されています。公式アプリでのアンバインドにより端末内の既存録音が消える可能性があるともREADMEは注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) BlackHole 2chをインストールし、`sudo killall coreaudiod`を実行。2) リポジトリをcloneし、`chmod +x scripts/build-app.sh`の後に`./scripts/build-app.sh`を実行。3) `open ~/Applications/BeanMic.app`で起動し、Bluetooth権限を許可。4) macOSの「システム設定 → サウンド → 入力」または音声入力アプリで`BlackHole 2ch`を選び、録音豆のボタンまたはBeanMicメニューから録音を開始します。ボタンのショートカット割り当てを使う場合はアクセシビリティ権限も許可します。

## 変更履歴

- 2026-12-23: 初回登録
