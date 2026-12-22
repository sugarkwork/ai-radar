---
name: "ioquake3"
genre: "other"
url: "https://github.com/ioquake/ioq3"
repo: "ioquake/ioq3"
license: "GPL-2.0"
stars: 2903
language: "C"
created: "2012-12-31"
updated: "2026-12-15"
forks: 635
open_issues: 157
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 96245
archived: false
flags: ["unverified"]
risk_notes: "Quake 3: ArenaまたはTeam Arenaをプレイするには別途ゲーム本体の購入が必要とREADMEに記載されている。ソースコードはGPLv2だが、ゲームデータは含まれない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134303837624189034"]
fetched_at: "2026-12-21T19:30:56.247237+00:00"
---

# ioquake3

## 出来ること

- Quake 3: Arena、Team Arenaおよびmod向けのベースエンジン。READMEはSDL 2、OpenAL、x86_64 Linux、Windows向けMinGW、AVIデモ録画、PNG、EmscriptenによるWeb対応などを主要機能として挙げている。

## 目的・背景

- ioquake3は、さらなる開発の土台となり、Quake 3: Arena、Team Arenaおよびmodをプレイするためのエンジンとして説明されている。ゲームソースコードはGPLv2で利用できるが、ゲームデータは含まれず、原作または拡張パックをプレイするにはゲームの購入が必要。

## 依存関係

- Unix系のaptベース環境向けに、READMEはcmakeとlibsdl2-devの導入例を示す。WindowsはVisual Studio Community EditionとCMake、macOSはXcodeとCMake、EmscriptenはEmscripten SDKが手順に含まれる。追加の依存関係や各プラットフォームの詳細条件はREADME記載範囲による。

## 実行条件

- READMEにはUnix系、Windows、macOS、Emscripten向けのビルド手順がある。Quake 3: ArenaまたはTeam Arenaをプレイする場合は別途ゲームデータが必要。Emscriptenではbaseq3のpk3ファイルをビルド出力先へ用意し、Webサーバー経由で配信する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unix系の例: `git clone git://github.com/ioquake/ioq3.git`、`cd ioq3`、`sudo apt install cmake libsdl2-dev`、`cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build`。生成物はbuildディレクトリに置かれる。

## 変更履歴

- 2026-12-22: 初回登録
