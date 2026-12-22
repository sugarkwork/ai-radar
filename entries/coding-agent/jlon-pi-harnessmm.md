---
name: "pi-harnessmm"
genre: "coding-agent"
url: "https://github.com/jlon/pi-harnessmm"
repo: "jlon/pi-harnessmm"
license: "Apache-2.0"
stars: 31
language: "TypeScript"
created: "2026-11-02"
updated: "2026-11-02"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 63
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122223179514961943"]
fetched_at: "2026-12-21T17:09:25.100536+00:00"
---

# pi-harnessmm

## 出来ること

- Pi向けのHarnessMM移植拡張。モデルが `<CHISEL_PLAN>` に条件付きの実行候補を記述し、root の terminal コマンド実行後、直前の receipt に対する guard が成立した候補を同じ terminal インターフェースで実行する。条件不成立、証拠が読めない場合、native error、selector abstention などではモデルに制御を戻す。READMEは、各置換について証明書を記録すると説明し、タスクの正しさや反実仮想のトークン数を証明するものではないと明記している。

## 目的・背景

- READMEによると、HarnessMMをPi拡張へ移植し、先行する判断で解決済みの後続手順について推論呼び出しを省くことを目的とする。READMEは、対象の参照実装との対応やテスト結果も報告しているが、ここでは作者による説明として扱う。

## 依存関係

- READMEに記載された導入方法は `pi install git:github.com/jlon/pi-harnessmm`。一時的に試す場合は `pi -e ./pi-harnessmm`。パッケージ依存関係の全一覧は、提供されたREADME本文からは確認できない。

## 実行条件

- Pi拡張として動作し、`terminal` ツールを登録する。READMEは、terminal がPiプロセスの権限でシェルコマンドを実行し、stdoutとstderrを別々に取得すると説明している。既定のコマンドタイムアウトは120秒。READMEの説明上、policy version 8および10では `HARNESSMM_TRAIN_PRIORS` が必要で、設定例では `HARNESSMM_POLICY` も示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install git:github.com/jlon/pi-harnessmm` を実行して導入する。詳細なポリシー設定や `<CHISEL_PLAN>` の記述例は公式READMEを参照。

## 変更履歴

- 2026-12-22: 初回登録
