---
name: "Release Downloader"
genre: "other"
url: "https://github.com/ziyuanhuishequ/release-downloader"
repo: "ziyuanhuishequ/release-downloader"
license: "Apache-2.0"
stars: 704
language: "JavaScript"
created: "2026-11-04"
updated: "2026-12-02"
forks: 49
open_issues: 10
commits_30d: 31
commit_cadence: "daily"
commits_90d: 54
size_kb: 37803
archived: false
flags: ["unverified"]
risk_notes: "READMEにある国内からのGitHub閲覧、回線数、速度向上、再開・自動切替等の効果は作者の説明であり、独立した実測や再現性は確認していない。README内で速度実測値が30 KB/sから200–300 KB/s、別箇所では50 MB/s超と異なる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131725888450658632"]
fetched_at: "2026-12-27T09:48:25.257108+00:00"
---

# Release Downloader

## 出来ること

- GitHub Releaseのファイルを複数リポジトリからまとめてスキャン・選択・ダウンロードし、リポジトリ、OS、ファイル種別ごとに整理するデスクトップアプリ。Chrome系ブラウザーとFirefox向け拡張も案内され、Releaseページからのダウンロードに対応するとREADMEに記載。READMEは国内からのGitHubページ閲覧、複数回線・分割ダウンロード、再開なども機能として説明しているが、速度や可用性の効果は作者の報告で独立検証していない。

## 目的・背景

- 複数のソフトウェアのReleaseページを個別に確認して各OS向けファイルを取得する手間と、ダウンロード後のファイル整理をまとめて扱う目的として説明されている。

## 依存関係

- README記載のビルド手順ではRust stable（推奨1.75以降）が必要。Windowsでビルドする場合はMSVCリンカーとVisual Studio Build Toolsの「デスクトップ開発（C++）」が必要。拡張の更新スクリプトを使う場合はPythonを実行する。

## 実行条件

- READMEはデスクトップ版をWindowsおよびmacOS向けとし、macOS配布物はIntelとApple siliconの両対応と説明。拡張はChrome、Edge、Brave、360、QQ等のChromium系とFirefox向け。拡張はZIPを展開し、ブラウザーの開発者モードから展開済みフォルダーを読み込む方式で、自動更新されない。macOS版は未署名・未公証のため初回起動時にGatekeeperの許可操作が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版はReleaseから対象OSの配布物を入手し、リポジトリ欄に`owner/repo`を1行ずつ入力して「スキャン」、取得するファイルを選択し、保存先を指定してダウンロードする。拡張は対応するZIPを展開し、Chrome系では`chrome://extensions`（Edgeは`edge://extensions`）で開発者モードを有効にして「展開済みの拡張機能を読み込む」からフォルダーを選ぶ。FirefoxもREADME記載のFirefox用配布ZIPがある。

## 変更履歴

- 2026-12-27: 初回登録
