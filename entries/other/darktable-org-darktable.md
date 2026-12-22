---
name: "darktable"
genre: "other"
url: "https://github.com/darktable-org/darktable"
repo: "darktable-org/darktable"
license: "GPL-3.0"
stars: 13737
language: "C"
created: "2012-03-21"
updated: "2026-12-22"
forks: 1558
open_issues: 639
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1395600
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:49:32.258817+00:00"
---

# darktable

## 出来ること

- 写真をデータベースで管理し、拡大縮小できるライトテーブルで閲覧し、RAW画像を現像・補正してローカルまたはリモートストレージへ書き出せる。READMEはオブジェクトマスク、ノイズ除去、アップスケールなどの任意AI機能も記載している。

## 目的・背景

- 写真家向けの写真ワークフローアプリ兼非破壊RAW現像ソフトとして説明されている。READMEは「無料のAdobe Lightroom代替品ではない」と明記している。

## 依存関係

- README記載のビルド依存関係一覧は今回の添付範囲に含まれていないため不明。既成パッケージではLua、OpenCL、OpenMP、Colordのサポート有無を`darktable --version`で確認でき、欠けていても起動は妨げないが利便性が低下すると説明されている。

## 実行条件

- 対応OSはLinux、FreeBSD、NetBSD、OpenBSD、Windows 10以降、macOS 15以降のApple Silicon。実用最小/推奨の目安はRAM 4/8 GB、空き容量250 MB/1 GB。GPUは必須ではないが推奨。AI機能は公式ビルドに含まれ既定では無効で、AI設定で有効化してモデルをダウンロードする。自前ビルドでは`-DUSE_AI=ON`または`build.sh`の`--enable-ai`を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのLatest releaseからOSに合うパッケージを選んでインストールする。現行安定版としてREADMEに記載されたバージョンは5.6.2。AI機能を使う場合は設定のAI preferencesで有効化し、モデルをダウンロードする。

## 変更履歴

- 2026-12-22: 初回登録
