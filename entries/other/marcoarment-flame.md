---
name: "FLAME"
genre: "other"
url: "https://github.com/marcoarment/flame"
repo: "marcoarment/flame"
license: "unknown"
flags: ["unverified"]
risk_notes: "品質・速度の効果はREADME記載の評価と著者の説明に基づく。READMEは評価対象に開発中に使用した素材が含まれること、小さな差は聞き取れない場合があること、客観指標にはそれぞれ限界があることを説明している。独立した再現確認は未実施。 GitHub APIでライセンスを確認できていません。"
stars: 816
forks: 24
open_issues: 3
size_kb: 8055
language: "C"
created: "2026-12-08"
updated: "2026-12-20"
archived: false
commits_30d: 31
commits_90d: 31
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134421815418352049"]
fetched_at: "2026-12-21T16:16:24.061819+00:00"
---

# FLAME

## 出来ること

- ForecastがLAMEに加えた、ポッドキャスト向けのMP3エンコーダー改変。READMEによると、CBRエンコード時にビットレートなどに応じた設定を適用し、コマンドラインまたはC APIから利用できる。出力は標準的なCBR MP3と説明されている。

## 目的・背景

- READMEは、特に64〜128 kbit/sの範囲で品質を改善し、低いビットレートでもポッドキャスト音声の品質を保つことを目的として説明している。品質比較は著者側の測定報告であり、素材や評価指標の限界が記載されている。

## 依存関係

- LAMEを基にしたC言語のソースコードを含む。READMEには別途必要な依存パッケージの一覧は記載されていない。

## 実行条件

- READMEにあるCLI例は、リポジトリ内でビルドした `lame/frontend/lame` を使い、WAV入力からMP3を出力する。サンプルレートや入力条件によってエンコード経路が異なる旨の説明がある。ビルド手順や対応OSの一覧はREADME記載範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 64 kbpsでエンコードする例：

```sh
lame/frontend/lame --cbr -b 64 input.wav output.mp3
```

READMEによると、CBRではFLAMEが既定で有効になり、追加のフラグやライブラリ呼び出しは不要。C APIでは `lame_init()` の後、入力サンプルレート、チャンネル数、モード、CBR、ビットレートを設定し、`lame_init_params()` を呼ぶ例が掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
