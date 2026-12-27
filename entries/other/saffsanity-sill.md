---
name: "Sill"
genre: "other"
url: "https://github.com/Saffsanity/sill"
repo: "Saffsanity/sill"
license: "Apache-2.0"
stars: 5665
language: "Swift"
created: "2026-09-22"
updated: "2026-12-27"
forks: 381
open_issues: 279
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 40864
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるiPad縦持ち時の上下分割レイアウトや、MacアプリのメニューをiPadのメニューバーに表示する詳細は、確認できたREADME本文では確認できない。READMEの記述を独立した実機検証として扱っていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124676304754630867"]
fetched_at: "2026-12-27T06:42:30.799955+00:00"
---

# Sill

## 出来ること

- Macの任意のウィンドウまたはデスクトップ全体をiPhone・iPadに表示し、タッチ、トラックパッド、キーボード、Apple Pencilで操作する。READMEによると、画面映像はHEVCで送信され、タップ・クリック・スクロール・キー入力はMacへ戻される。接続は同一ネットワーク、USB、Direct Wireless Connection、または利用者自身のVPNに対応。双方向クリップボード共有も説明されている。

## 目的・背景

- Mac上のウィンドウをiPhone・iPadから使うためのアプリ。READMEは、アカウントや中継サーバーを介さず、Macと端末を直接接続すると説明している。

## 依存関係

- READMEに記載された映像処理はmacOSのScreenCaptureKitとVideoToolboxを使用し、入力操作にはMac側のAccessibility許可が必要。Mac側で画面収録の許可が必要で、macOS 15以降ではローカルネットワークの許可も必要とされる。

## 実行条件

- MacはApple siliconまたはIntelプロセッサ搭載、macOS 14以降。iPhoneはiOS 17以降、iPadはiPadOS 17以降。両端末は同一ネットワーク、USB接続、近距離のDirect Wireless Connection、または利用者自身のVPNで接続する。READMEにはMac版とiPhone・iPad版はいずれも無料と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された前提に沿って、Mac版とiPhone・iPad版を用意し、必要な画面収録・アクセシビリティ・ローカルネットワークの許可を設定する。両端末を同一ネットワーク、USB、近距離のDirect Wireless Connection、または利用者自身のVPNで接続する。ペアリングコードはカメラで読み取るか手入力できる。接続後、端末でMacのウィンドウまたはデスクトップを選んで操作する。

## 変更履歴

- 2026-12-27: 初回登録
