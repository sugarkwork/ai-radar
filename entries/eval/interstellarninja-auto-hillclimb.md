---
name: "auto-hillclimb"
genre: "eval"
url: "https://github.com/interstellarninja/auto-hillclimb"
repo: "interstellarninja/auto-hillclimb"
license: "MIT"
stars: 64
language: "Python"
created: "2026-12-07"
updated: "2026-12-15"
forks: 7
open_issues: 5
commits_30d: 64
commit_cadence: "daily"
commits_90d: 64
size_kb: 2846
archived: false
flags: ["unverified"]
risk_notes: "README記載のHermes実験は18件の小規模タスクによる作者側のデモで、一般的な性能向上を示すベンチマークではない。実験結果や各連携先の実運用条件は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2132305072444899740"]
fetched_at: "2026-12-26T20:39:13.663297+00:00"
---

# auto-hillclimb

## 出来ること

- エージェントハーネスを対象に、提案者が作った変更案を評価し、基準を超えた場合に保持候補とする反復最適化ループを提供する。対象は指示、ツール説明、設定、コードなど。ケースセットを実行前に固定してハッシュ化し、変更前のハーネスを2回評価してノイズを測定する。各変更案を変更なしの対照と比較し、探索に使っていないケースでも勝者を確認する。支出上限の設定、試行の台帳記録、推論なしの判断再計算にも対応する。リリース操作は人が行う。READMEのHermes例では、作者の記録上、held-out評価が0.67から0.83になったとされるが、18件の小規模タスクによるデモであり、ベンチマーク結果ではないとREADME自身が説明している。

## 目的・背景

- エージェントの改善を試みる際、評価基準や採点側を変更案の提案者が操作できないようにし、同一条件の対照評価とノイズ測定、held-outケースでの確認を通じて、偶然の改善を勝ちとして扱いにくくすることを目指す。READMEは性能向上を保証せず、「試みを公正にする」仕組みとして説明している。

## 依存関係

- READMEによると、コア依存はpydanticとpyyaml。LAB judgeのクライアントは追加依存で、Anthropic用には `uv sync --extra anthropic` を案内している。

## 実行条件

- README記載の導入条件はuvとPython 3.12以降で、クローン後に `uv sync` を実行する。PyPIパッケージはまだない。Hermes、pi、openclawの各ターゲットはmacOS sandbox上でエージェントを実行し、Linuxでは `sandbox: auto` が非隔離で実行するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の記録済みHermes実験を、推論やネットワーク接続なしで確認するには、リポジトリをクローンして `uv sync` を実行し、`uv run auto-hillclimb report examples/hermes_preflight_1/run` で記録済みスコアを表示する。`uv run auto-hillclimb replay examples/hermes_preflight_1/run` で記録されたスコアから各判断を再計算する。実際のハーネスを対象にする手順はREADMEから `docs/guides/quickstart-hermes.md` に案内されている。

## 変更履歴

- 2026-12-26: 初回登録
