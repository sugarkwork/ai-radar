---
name: "Signls"
genre: "other"
url: "https://github.com/emprcl/signls"
repo: "emprcl/signls"
stars: 276
forks: 8
open_issues: 3
size_kb: 709
language: "Go"
created: "2024-05-30"
updated: "2026-08-07"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120038746426950027"]
fetched_at: "2026-11-27T08:14:12.394459+00:00"
---

# Signls

## 出来ること

- 作曲やライブ演奏向けの、ターミナルで動作する非線形の生成 MIDI シーケンサーです。グリッド上のノードを操作し、再生・停止、ミュート、テンポや音階の変更などができます。キー割り当てや配色テーマを変更でき、バンクファイルにグリッドを保存できます。

## 目的・背景

- READMEでは、音楽の作曲とライブパフォーマンス向けのツールと説明されています。OrcaとNodalから着想を得たと作者が述べています。

## 依存関係

- READMEに記載されたビルド条件ではGo 1.26.4以上が必要です。Linuxでビルドする場合はlibasound2-devも案内されています。

## 実行条件

- Linux、macOS、Windows向けの実行ファイルが案内されています。配布ビルドの対応アーキテクチャは、Linuxがx86-64とarm64、macOSがIntelとApple Silicon、Windowsがx86-64です。作者によると、ビルドはLinuxでのみテストされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動導入では、GitHub Releasesから利用環境向けのアーカイブを取得し、展開したディレクトリで `./signls` を実行します。Linux/macOSではREADME記載のインストールスクリプトも案内されています。起動後に `?` でキー操作を確認できます。設定ファイルとバンクファイルの保存先はユーザー設定ディレクトリで、`--config` と `--bank` でパスを指定できます。

## 変更履歴

- 2026-12-04: 初回登録
