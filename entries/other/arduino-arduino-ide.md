---
name: "Arduino IDE 2.x"
genre: "other"
url: "https://github.com/arduino/arduino-ide"
repo: "arduino/arduino-ide"
license: "AGPL-3.0"
stars: 3545
language: "TypeScript"
created: "2021-02-08"
updated: "2026-12-24"
forks: 687
open_issues: 659
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 150517
archived: false
flags: ["unverified"]
risk_notes: "投稿はArduino IDE 2.x自体を「一鍵烧进板子（一回の操作でボードへ書き込む）」と紹介しているが、READMEはコンパイルとアップロードを説明するのみで、その操作数や具体的な手順は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AIExplorerTim/status/2130504463060541667"]
fetched_at: "2026-12-28T23:27:40.027943+00:00"
---

# Arduino IDE 2.x

## 出来ること

- Arduino IDE 2.xのソースコードを提供する公式リポジトリ。READMEによると、Theia IDE frameworkを基盤にElectronで構築され、コンパイルとアップロードなどのバックエンド処理はdaemon modeで動作するarduino-cliインスタンスに委ねる。

## 目的・背景

- READMEはIDE 1.xからの大規模な書き直しで、旧版とはコードを共有せず、以前のメジャーバージョンと同様のインターフェースと利用体験を保ち、移行を容易にすることを目指したと説明している。

## 依存関係

- READMEに明記された構成要素はTheia IDE framework、Electron、daemon modeで実行するarduino-cli。

## 実行条件

- READMEはソースリポジトリを示し、最新版リリースとnightly buildの入手先としてArduino公式ソフトウェアダウンロードページを案内している。README本文には対応OSや実行要件の記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従いArduino公式ソフトウェアダウンロードページからリリース版またはnightly buildを入手する。具体的なボードへの書き込み操作手順はREADMEに記載されていない。

## 変更履歴

- 2026-12-28: 初回登録
