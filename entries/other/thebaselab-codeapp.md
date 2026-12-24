---
name: "Code App"
genre: "other"
url: "https://github.com/thebaselab/codeapp"
repo: "thebaselab/codeapp"
license: "MIT"
stars: 4020
language: "Swift"
created: "2020-12-15"
updated: "2026-12-23"
forks: 407
open_issues: 588
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 24
size_kb: 84076
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能計画の完了項目として記載しているが、各機能の現行版での実用性や再現性は独立確認していない。投稿にある「VS Codeに近いUI」「オフライン開発」「Python/Javaのスマート補完」などの表現は投稿者の説明であり、READMEだけでは個別の動作条件や範囲を確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135826023031963809"]
fetched_at: "2026-12-24T02:07:25.155001+00:00"
---

# Code App

## 出来ること

- 公式READMEは、Git clone・commit・diff・push・pull、70以上のコマンドを利用できる組み込みターミナル、Node.jsとPHPのローカルWeb開発環境、組み込みPython、WebAssemblyとclangによるC/C++ランタイム、OpenJDKによるJava、SSH、PythonとJavaのLSP対応を機能として挙げている。これらはREADMEの説明であり、現行版での独立した動作確認結果ではない。

## 目的・背景

- READMEによると、このリポジトリはiPad向けアプリのソースコードを公開し、VS Codeをデザインの参考にしながらmonaco-editorとネイティブコードで主要機能を提供する計画。アプリはApp StoreとTestFlightで配布されている。

## 依存関係

- READMEは、組み込み言語のソース元としてCPython 3.9.2、Clang 14.0.0、PHP 8.3.2、Node.js 18.19.0、OpenJDK 8の各リポジトリを挙げている。

## 実行条件

- READMEに記載されたビルド手順は、リポジトリをcloneし、`./downloadFrameworks.sh`を実行して`Code.xcodeproj`を開くもの。シミュレータで実行する場合はCodeUI targetに切り替えてビルドする。必要なXcode/macOS/iPadOSのバージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合のREADME記載手順: 1. `git clone https://github.com/thebaselab/codeapp` 2. `./downloadFrameworks.sh` 3. `Code.xcodeproj`を開く 4. シミュレータで実行する場合はCodeUI targetを選ぶ 5. Buildを実行する。App StoreまたはTestFlightから入手する方法もREADMEに案内されている。

## 変更履歴

- 2026-12-24: 初回登録
