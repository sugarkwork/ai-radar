---
name: "scrcpy"
genre: "other"
url: "https://github.com/Genymobile/scrcpy"
repo: "Genymobile/scrcpy"
license: "Apache-2.0"
stars: 156812
language: "C"
created: "2017-11-21"
updated: "2026-12-06"
forks: 14367
open_issues: 2967
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 63
size_kb: 9423
archived: false
flags: ["unverified"]
risk_notes: "投稿の「ロック画面後も操作可能」は、READMEの「Android device screen offでのミラーリング」より広い表現。ロック状態での動作範囲はREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/awe0_io/status/2120917353429152192"]
fetched_at: "2026-12-07T23:41:40.269747+00:00"
---

# scrcpy

## 出来ること

- 公式READMEによると、USBまたはTCP/IPで接続したAndroid端末の映像・音声をPCにミラーリングし、PCのキーボードとマウスで操作できる。root権限や端末へのアプリのインストールは不要。画面消灯中のミラーリング、録画、コピー＆ペーストなども機能として挙げられている。READMEは性能の目安として端末により30〜120fps、遅延35〜70msなどを記載しているが、個別環境での実測値ではない。

## 目的・背景

- READMEはscrcpyを、Android端末の画面を表示し操作する軽量なアプリケーションとして説明している。Linux、Windows、macOSに対応する。

## 依存関係

- 端末側はAndroid API 21（Android 5.0）以上が必要。音声転送はAPI 30（Android 11）以上。通常の利用では端末のUSBデバッグを有効にする。

## 実行条件

- Linux、Windows、macOS向け。通常利用ではUSBまたはTCP/IPで端末を接続し、USBデバッグを有効にする。一部端末ではキーボード・マウス操作のため追加の「USB debugging (Security Settings)」設定と再起動が必要になる場合がある。USBデバッグ不要のOTGモードもREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、公式GitHubリポジトリから利用OS向けの取得・実行方法を確認する。Android端末でUSBデバッグを有効にしてPCへ接続し、scrcpyを起動する。無線接続はREADMEのTCP/IP接続手順を参照する。READMEは公式配布元をこのGitHubリポジトリのみとし、無関係な配布サイトから取得しないよう注意している。

## 変更履歴

- 2026-12-07: 初回登録
