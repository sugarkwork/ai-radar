---
name: "Instruments"
genre: "other"
url: "https://github.com/wustep/instruments"
repo: "wustep/instruments"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-11-08"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 100
size_kb: 600301
archived: false
flags: ["unverified"]
risk_notes: "操作説明の続きが入力されたREADMEの末尾で途切れているため、MIDIの読み込み方法、依存関係、実行条件はこの資料から確認できない。シミュレーションの実用性・再現性は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132362452713283878"]
fetched_at: "2026-12-26T18:45:50.591296+00:00"
---

# Instruments

## 出来ること

- 公式READMEによると、16種のアコースティック楽器をブラウザー上でリアルタイムに物理シミュレーションする。録音済みサンプルを再生せず、ハンマー、弓、指、エアジェット、リード、唇、マレットで弦・管・膜・棒を駆動するモデルを使う。コンピューターキーボードまたはMIDIキーボードで演奏でき、複数パートのMIDIファイルを読み込んでオーケストラを組めるとREADMEは説明している。

## 目的・背景

- READMEは、音をサンプルから再生するのではなく、楽器の発音機構を物理モデルとしてリアルタイムに扱うブラウザー楽器として紹介している。

## 依存関係

- READMEの確認できた範囲では、依存関係の記載を確認できない。

## 実行条件

- READMEにはブラウザーでの利用案内がある。WebGL2がない環境では3D表示ボタンがないと記載されている。詳細なブラウザー要件やローカル実行条件は、提供されたREADMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWebアプリを開き、楽器を選んで画面上の鍵盤またはコンピューターキーボードで演奏する。キーボード配列は白鍵が `A S D F G H J K L ; '`、黒鍵が `W E T Y U O P`。`Z`/`X`または`-`/`=`でオクターブを移動し、`C`/`V`でベロシティを変更する。MIDIキーボードも利用できる。

## 変更履歴

- 2026-12-26: 初回登録
