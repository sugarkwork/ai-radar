---
name: "VHS"
genre: "video-gen"
url: "https://github.com/charmbracelet/vhs"
repo: "charmbracelet/vhs"
stars: 21669
forks: 523
open_issues: 182
size_kb: 40594
language: "Go"
created: "2022-07-19"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 33
commits_90d: 41
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2133564811107528738"]
fetched_at: "2026-12-25T06:26:16.790192+00:00"
---

# VHS

## 出来ること

- 端末操作を.tapeファイルに記述してGIFを生成する。READMEではMP4、WebM、PNG連番の出力、端末操作からのテープ記録、複数形式への同時出力も説明している。

## 目的・背景

- CLIツールのデモや統合テスト向けに、端末の操作手順をコードとして管理する。

## 依存関係

- ffmpegをPATH上で利用できる必要がある。Dockerでの実行方法も記載されている。

## 実行条件

- READMEにはLinux、macOS、Windows向けバイナリと各種インストール方法が掲載されている。Go経由では `go install github.com/charmbracelet/vhs@latest` を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VHSとffmpegを用意し、`vhs new demo.tape` を実行する。生成したファイルに `Output demo.gif`、`Type "echo 'Welcome to VHS!'"`、`Enter`、`Sleep 5s` を順に記述して保存する。`vhs demo.tape` を実行するとdemo.gifを出力する。

## 変更履歴

- 2026-12-25: 初回登録
