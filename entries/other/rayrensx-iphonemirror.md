---
name: "iPhoneMirror"
genre: "other"
url: "https://github.com/RayrenSX/iPhoneMirror"
repo: "RayrenSX/iPhoneMirror"
license: "GPL-3.0"
stars: 2092
language: "C#"
created: "2026-07-11"
updated: "2026-11-18"
forks: 160
open_issues: 6
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 126887
archived: false
flags: ["unverified"]
risk_notes: "公開プレビュー版で、商用 Authenticode 署名はありません。WindowsでSmartScreenまたは「未知の発行元」の警告が表示される場合があります。Apple Screen Captureは私有プロトコルを使用し、将来のiOS更新で調整が必要になる可能性があります。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/fhwofjow51260/status/2119777025993081053"]
fetched_at: "2026-11-25T01:17:50.861556+00:00"
---

# iPhoneMirror

> 出典の確認日時: 2026-11-25 01:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- WindowsでUSBまたはローカルネットワークのAirPlayを使い、iPhone/iPadの画面とシステム音声をミラーリングします。複数端末の個別セッション、スクリーンショット、OBSで使える独立ウィンドウ、ログ表示に対応。Bluetooth BLE HIDによるマウス・キーボード操作もありますが、iOSのAssistiveTouchなどの条件があり、多指タッチは注入できません。

## 目的・背景

- USB有線接続とAirPlay受信を、プレビュー、音声、OBS、多端末セッションで共通して扱うWindows向けツールです。メディアはローカルまたはLAN内で処理し、プロジェクトのクラウド中継を使わないとREADMEは説明しています。なおREADME冒頭では、実機で利用可能なネイティブメディア経路を確立できず、該当する入口を削除した旨も記載されています。

## 依存関係

- 有線接続にはApple USBサポートが必要で、Apple DevicesまたはApple Mobile Device Supportを含むiTunesデスクトップ版を利用できます。無線検出にはWindows 10/11内蔵のDNS-SDを使います。配布版には.NETランタイムと独立したドライバー管理ツールが含まれます。

## 実行条件

- 公式ビルドの対応環境はWindows 10/11 x64です。Windows ARM64はUSBカーネルドライバーと無線ランタイムのARM64版がないため非対応。無線接続は同一の信頼できるLANが必要です。有線投屏には端末の信頼設定と、ドライバー管理ツールによるドライバー状態の確認が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから `iPhoneMirror-Setup-v*-x64.exe` を入手して実行し、iPhone/iPadをUSB接続してロックを解除し、「このコンピュータを信頼」を選択します。アプリの「ドライバー」から対象端末のドライバーをインストールし、「投屏来源」で端末を選んで「開始投屏」を押します。無線の場合はPCと端末を同じ信頼できるLANに接続します。

## 変更履歴

- 2026-12-05: 初回登録
