---
name: "Ink"
genre: "other"
url: "https://github.com/inkle/ink"
repo: "inkle/ink"
license: "MIT"
stars: 5172
language: "C#"
created: "2016-01-23"
updated: "2026-11-16"
forks: 560
open_issues: 374
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 9072
archived: false
flags: ["unverified"]
risk_notes: "投稿の「コードを一行も知らなくてよい」という一般化や、AIがゲーム全体を生成するという説明は、READMEでは確認できない。READMEはInkをスクリプト言語として説明し、Inkyを使う非技術者向けチュートリアルも案内している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xclayo/status/2135707074554204225"]
fetched_at: "2026-12-24T17:36:31.042286+00:00"
---

# Ink

## 出来ること

- 分岐のあるインタラクティブな物語をInkで記述し、コンパイルしてゲームに組み込める。READMEでは、Inkyを使った執筆、Unity連携、inklecateによるコマンドラインでのコンパイルを案内している。

## 目的・背景

- テキスト中心のゲームや、グラフィカルなゲーム内の分岐ストーリー向けに設計されたスクリプト言語。READMEは、学びやすさと高度な構成機能の両立を設計意図として説明している。

## 依存関係

- README記載の開発・ビルド要件は.NET SDK 6.0以上。Unityで利用する場合は別リポジトリのink-unity-integrationが案内されている。

## 実行条件

- inklecateの実行には.NET Runtime 6.0以上が必要とREADMEに記載。コマンド例としてMac/LinuxとWindowsが示され、自己完結型の公開例としてwin-x64、linux-x64、osx-x64が挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Inkyを入手し、READMEが案内する基本チュートリアルから始める。コマンドラインでは`myStory.ink`を作成し、Windowsなら`inklecate.exe -p myStory.ink`、Mac/Linuxなら`./inklecate -p myStory.ink`でプレビューできる。`-p`を外すとコンパイル済みJSONを出力する。

## 変更履歴

- 2026-12-24: 初回登録
