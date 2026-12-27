---
name: "裘钟 · Rime Desktop"
genre: "other"
url: "https://github.com/oodzchen/rime-desktop"
repo: "oodzchen/rime-desktop"
license: "BSD-3-Clause"
stars: 200
language: "Rust"
created: "2026-11-29"
updated: "2026-12-25"
forks: 7
open_issues: 1
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 1569
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2136810259394028001"]
fetched_at: "2026-12-27T04:31:51.173444+00:00"
---

# 裘钟 · Rime Desktop

## 出来ること

- Rimeの設定をGUIから管理し、既定の入力方案、候補数、中文・英語や句読点、簡繁字、絵文字、全角・半角、単字などを調整できる。内蔵の方案・詞庫ディレクトリから遠隔ダウンロード、更新確認、アンインストールができ、カスタム配方アドレスやミラー・プロキシ設定にも対応するとREADMEに記載されている。

## 目的・背景

- YAMLファイルのコピーや編集をせず、Rimeの設定を視覚的に管理するためのデスクトップツール。READMEでは、Rime本体のインストールは行わず、設定管理を担うと説明している。

## 依存関係

- READMEはRustとSlintで開発し、ネイティブのUI描画を使うと説明している。Windowsの配布物はランタイムを静的リンクしており追加依存不要との記載がある。

## 実行条件

- 事前に各OS向けRime（Windows: 小狼毫、macOS: 鼠须管、Linux: Fcitx5-RimeまたはIBus-Rime）をインストールし、一度有効化して設定ディレクトリを生成しておく。対応環境はLinux（Fcitx5、IBus）、macOS（鼠须管）、Windows（小狼毫）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応OSにRimeをインストールして一度有効化する。2. GitHub ReleasesからOSに合う配布物を取得する。3. WindowsはZIPを展開して`rime-desktop.exe`を実行、macOSはZIP内のアプリを実行するかDMGからアプリケーションへ移動、LinuxはDEB/RPMをインストールするか、tar.gzを展開して`./install.sh`または`./rime-desktop`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
