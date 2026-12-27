---
name: "Crimson Comet"
genre: "3d-motion"
url: "https://github.com/StarKnightt/rollercoaster"
repo: "StarKnightt/rollercoaster"
stars: 27
forks: 7
open_issues: 0
size_kb: 3864
language: "HTML"
created: "2026-12-08"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131509342595641487"]
fetched_at: "2026-12-27T14:43:57.962174+00:00"
---

# Crimson Comet

## 出来ること

- ブラウザー上で前席視点の走行、または園内からのシネマティック視点でジェットコースターを体験できる。READMEでは、トラック、園内、群衆、空、水、音、UIをコードで生成し、Web Audioで効果音とオリジナルの園内ワルツを合成すると説明している。

## 目的・背景

- READMEによると、画像ファイル、3Dモデル、音声録音を使わず、コードで一式を構成したブラウザー向け作品。本文の規模や性能値はREADMEに記載された作者側の説明・測定結果であり、独立した検証ではない。

## 依存関係

- READMEはthree.jsを使用し、three.jsを同梱した単一のindex.htmlとして動作すると説明している。開発・ビルド手順ではpnpmを使用する。

## 実行条件

- READMEの手順では、現行ブラウザーでindex.htmlを開く。WebGPUが利用できる場合はWebGPUを使い、利用できない場合はWebGL2へフォールバックすると記載。音声は最初のクリックまたはタップ後に開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル実行はindex.htmlを現行ブラウザーで開く。変更する場合はリポジトリをcloneし、pnpm installの後、pnpm devで開発サーバーを起動する。配布用ファイルの再生成にはpnpm buildを実行する。操作はEnterまたはSpaceで開始、ドラッグで視点変更、Mで音声切替、Fで全画面表示。

## 変更履歴

- 2026-12-27: 初回登録
