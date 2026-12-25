---
name: "Prusa-Firmware-Buddy"
genre: "other"
url: "https://github.com/prusa3d/Prusa-Firmware-Buddy"
flags: ["unverified"]
risk_notes: "ファームウェアのソースはGPLv3、グラフィックとデザインはCC BY-NC-SA 4.0。フォントは別ライセンス。カスタムファームウェアの実機への導入には基板のappendixを破断する必要があるとREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
repo: "prusa3d/Prusa-Firmware-Buddy"
stars: 1661
forks: 440
open_issues: 465
size_kb: 214254
language: "C"
created: "2019-12-19"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133551360465616905"]
fetched_at: "2026-12-25T03:03:14.284086+00:00"
---

# Prusa-Firmware-Buddy

## 出来ること

- Original Prusa MINI/MINI+、MK3.5、MK3.9、MK4、XL、CORE One向けのファームウェアソースとリリースを収録。プリンターとビルド構成を選び、CMakeを利用してファームウェアをビルドできる。

## 目的・背景

- 32ビットARMマイクロコントローラー搭載のOriginal Prusa 3Dプリンター向け。READMEでは印刷の中核ドライバーにMarlin、入力シェーパーのコードにKlipperを利用したと記載されている。

## 依存関係

- READMEの要件はPython 3.8以降とシステムにインストールされたrequests。ビルドはCMakeが駆動し、utils/build.pyがそのラッパーとして動作する。

## 実行条件

- READMEは全プラットフォームでIDEを使わないビルド手順を案内している。生成物の保存先は./build/products。XLの補助コントローラーを自動書き込みする場合、対象にはPuppy Bootloaderが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.8以降とrequestsを用意し、git clone https://github.com/prusa3d/Prusa-Firmware-Buddy.git で取得する。リポジトリのルートで python utils/build.py --preset mini,xl --build-type debug を実行する。引数なしでは全対応機種とブートローダー設定のreleaseビルドを作成する。最終版には --final を指定する。

## 変更履歴

- 2026-12-25: 初回登録
