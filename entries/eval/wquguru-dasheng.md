---
name: "大声读 · ReadAloud"
genre: "eval"
url: "https://github.com/wquguru/dasheng"
repo: "wquguru/dasheng"
license: "unknown"
stars: 148
forks: 20
open_issues: 0
size_kb: 1547
language: "JavaScript"
created: "2026-09-20"
updated: "2026-12-12"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138628996002726078"]
fetched_at: "2026-12-31T17:10:21.826072+00:00"
---

# 大声读 · ReadAloud

## 出来ること

- 英語音読をストリーミング認識し、読み上げた語を画面上で追跡する。音声評価サービスでは音素認識・強制アラインメント・GOPに基づいて音素、単語、文の発音を評価し、読み間違いの種類はJevで判定する。READMEによると、逐語の強勢・イントネーション曲線は未実装で、韻律評価は文単位。

## 目的・背景

- READMEでは、文字起こしだけでは音声上の発音誤りを判別できない点に対し、ストリーミングASR、音響ベースの発音評価、Jevによるテキスト判定を組み合わせる構成を説明している。

## 依存関係

- Next.jsアプリ、Confucius4-R2T2 ASR（またはmock）、Python製の発音評価サービス、wav2vec2系音素認識・GOP評価器、Jev APIを使用する構成。実ASRやJev接続には設定値が必要。READMEにあるモデル・依存先や対応方式を記載したもので、独立検証ではない。

## 実行条件

- README記載では、ページ実行にNode.js 20以降。発音評価サービスは64ビットCPU、Python 3.11、uvを使用し、GPU不要。モデル等に約2.5GBのディスク容量が必要。ASRはmockで試せるほか、有道の中継または自前サービスを使う手順が記載されている。Windowsは未検証とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`npm install`、`npm run dev`。mockモードではマイクを使わず判定経路を試せる。発音評価を使う場合は`npm run pronounce:setup`でPython環境とモデルを準備し、`npm run pronounce`でサービスを起動する。実ASRとJevを使うにはREADMEの環境変数設定が必要。

## 変更履歴

- 2026-12-31: 初回登録
