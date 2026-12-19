---
name: "Surge XT"
genre: "other"
url: "https://github.com/surge-synthesizer/surge"
repo: "surge-synthesizer/surge"
stars: 4240
forks: 530
open_issues: 147
size_kb: 520338
language: "C"
created: "2018-09-20"
updated: "2026-12-16"
archived: false
license: "GPL-3.0"
commits_30d: 39
commits_90d: 91
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2133979103867064342"]
fetched_at: "2026-12-19T02:19:01.410670+00:00"
---

# Surge XT

## 出来ること

- READMEはSurge XTを無料・オープンソースのハイブリッドシンセサイザーと説明している。ミュージシャン向けには、ソースビルドではなく公式サイトから対応バイナリをダウンロードするよう案内している。

## 目的・背景

- READMEによると、SurgeはVember AudioのClaes Johansonが開発・販売していた商用製品として始まり、2018年9月に一部未完成のSurge 1.6がGPL3で公開された。その後、開発者グループが改善を続けている。

## 依存関係

- ソースからのビルドにはCMake、Git、Git submoduleが必要。Windowsでインストーラーを作る場合はInno Setupと7-ZipをPATHに追加する必要がある。VST2を個人利用向けにビルドする場合は、別途VST2 SDKが必要。

## 実行条件

- READMEはWindows、macOS、Linux向けのビルド環境案内を示す。通常のビルドではRelease構成を使い、CMakeで構成してビルドする。ミュージシャン向けの各プラットフォーム対応バイナリは公式サイトで配布すると記載されている。VST2ビルドは個人利用向けで、再配布できない場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用ビルド手順（README記載）:
```sh
git clone https://github.com/surge-synthesizer/surge.git
cd surge
git submodule update --init --recursive
cmake -Bbuild -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target surge-staged-assets
```
READMEは生成物が`build/surge_xt_products`に置かれるとしている。ミュージシャン向けの利用では、READMEの案内に従い公式サイトから対応バイナリを取得する。

## 変更履歴

- 2026-12-19: 初回登録
