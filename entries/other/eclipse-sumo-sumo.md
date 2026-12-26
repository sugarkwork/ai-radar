---
name: "Eclipse SUMO"
genre: "other"
url: "https://github.com/eclipse-sumo/sumo"
repo: "eclipse-sumo/sumo"
license: "EPL-2.0"
stars: 4345
language: "Python"
created: "2017-10-27"
updated: "2026-12-24"
forks: 1812
open_issues: 4887
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1585888
archived: false
flags: ["unverified"]
risk_notes: "READMEではBlender連携や、Blenderの街並みに車両を取り込む手順は確認できない。投稿にある「fills the streets with traffic」がBlender上で直接実現できるかは未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2136571577240088752"]
fetched_at: "2026-12-26T16:26:48.179908+00:00"
---

# Eclipse SUMO

## 出来ること

- 道路ネットワークや複数の交通手段を扱う、移植性の高い微視的交通シミュレーションを行う。READMEは大規模道路ネットワークへの対応を説明している。

## 目的・背景

- SUMOは「Simulation of Urban MObility」の略称。READMEによると、主にドイツ航空宇宙センターの交通システム研究所の職員が開発している。

## 依存関係

- Ubuntuで最小構成をソースからビルドする場合、README記載の依存パッケージはcmake、g++、make、libxerces-c-dev、python3。GUIやオプション依存を含むビルドでは、READMEは別の依存パッケージ一覧を案内している。

## 実行条件

- Windows向けにはコンパイル済みバイナリを提供。Linuxではディストリビューションのパッケージ、Ubuntu PPA、openSUSE Build Serviceも案内されている。PyPIからは `python -m pip install eclipse-sumo` で公開リリースを導入できる。READMEにはmacOSのCIバッジもあるが、具体的な実行条件はこのREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開リリースを導入する場合は `python -m pip install eclipse-sumo`。Ubuntuで最小構成をソースビルドする場合は、SUMOのソースディレクトリで `export SUMO_HOME="$PWD"` を設定し、依存パッケージを導入後、README記載のCMake設定（FOX、Python・Java・C#バインディングを無効化）で構成して `cmake --build build-minimal --target sumo -j"$(nproc)"` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
