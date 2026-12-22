---
name: "sfizz"
genre: "other"
url: "https://github.com/sfztools/sfizz"
repo: "sfztools/sfizz"
license: "BSD-2-Clause"
stars: 535
language: "C++"
created: "2019-07-29"
updated: "2026-12-21"
forks: 104
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24190
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:13:23.581301+00:00"
---

# sfizz

## 出来ること

- 公式READMEによると、SFZパーサーとシンセサイザーのC++ライブラリで、JACKスタンドアロンクライアントも含みます。LV2ホストで利用でき、C/C++プログラムへの組み込みにも対応します。プラグインを探している場合は、2023年のリポジトリ再編後は別リポジトリのsfizz-uiが案内されています。

## 目的・背景

- SFZ音源を扱うライブラリとして公開されています。READMEではプロジェクトを趣味の開発者が支えていると説明しています。

## 依存関係

- 公開ヘッダーにはサードパーティのヘッダー依存がなく、ビルドにはCMake 3.19以上とC++17が必要です。音声ライブラリはdr_libs（既定）またはlibsndfileを選択してビルドできます。

## 実行条件

- WindowsとmacOS向けのリリース、Linux向けのOBSビルドがREADMEに案内されています。ソースからビルドする場合はREADMEが案内するBUILDING.mdを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CMakeプロジェクトへの組み込み例として、READMEは`cmake/CPM.cmake`を読み込み、`CPMAddPackage`で`sfztools/sfizz`のバージョンとタグを指定し、対象に`sfizz::static`をリンクする手順を掲載しています。例では`project(... LANGUAGES C CXX)`としてCXXも有効にします。

## 変更履歴

- 2026-12-22: 初回登録
