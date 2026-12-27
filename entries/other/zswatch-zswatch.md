---
name: "ZSWatch"
genre: "other"
url: "https://github.com/ZSWatch/ZSWatch"
repo: "ZSWatch/ZSWatch"
license: "GPL-3.0"
stars: 3493
language: "C"
created: "2022-08-27"
updated: "2026-11-26"
forks: 344
open_issues: 34
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 262258
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125054297557938237"]
fetched_at: "2026-12-27T19:58:48.881425+00:00"
---

# ZSWatch

## 出来ること

- Zephyr RTOSを基盤とするスマートウォッチのファームウェアとハードウェア設計を提供。READMEでは、ジェスチャー操作、手首を上げた際の画面起動、歩数計測、切り替え可能な文字盤、天気・通知表示などを機能として挙げている。iOSは公式コンパニオンアプリを案内し、Android版は実験的で招待が必要としている。

## 目的・背景

- スマートウォッチのハードウェアとソフトウェアを一から作るプロジェクト。開発向けWatchDKは完成品と同じnRF5340、センサー、ディスプレイを搭載し、開発・デバッグ用ヘッダーを備える。小型の最終版ウォッチハードウェアは開発中とREADMEに記載されている。

## 依存関係

- Zephyr RTOSを使用。ハードウェア設計にはKiCadを使用。ビルドに必要なツールチェーンや環境設定はREADMEが案内する公式Toolchain & Build Guideを参照。

## 実行条件

- WatchDKはUSB-C給電で動作し、バッテリーは任意。README記載の価格は99ドル。コンパイルと書き込みには公式Toolchain & Build Guideの環境設定が必要。Android公式コンパニオンアプリは招待アクセスが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. WatchDKを用意し、READMEから公式Quick Startを開く。
2. 公式Toolchain & Build Guideに従って開発環境を設定し、ファームウェアをビルドして書き込む。
3. スマートフォンとの接続は公式Companion Appを設定する。AndroidではREADME記載の招待条件に留意する。

## 変更履歴

- 2026-12-27: 初回登録
