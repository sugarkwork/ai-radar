---
name: "IMPOSSIBLE"
genre: "other"
url: "https://github.com/Kodoque1/super-demo"
repo: "Kodoque1/super-demo"
license: "unknown"
stars: 6
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 28839
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できません。READMEでは実機での動作は未試験とされています。README記載のエミュレーター上の検証結果は作者の報告で、独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2137023607025070590"]
fetched_at: "2026-12-27T10:09:22.800393+00:00"
---

# IMPOSSIBLE

## 出来ること

- READMEによると、追加チップなし・4 MBカートリッジ向けのスーパーファミコンデモで、59秒の間に12種類の表現を順に実行します。反射、顔・髪・布・水・炎・剛体・人物のシミュレーション、点群状の石像表現などを含みます。デモは自動再生で、パッド入力には反応しません。

## 目的・背景

- READMEは、限られたカートリッジ容量と処理条件で複数の描画・シミュレーション表現を動かすデモとして説明しています。各シーンで本体が実行時に計算する内容と、事前計算した内容を分けて記載しています。

## 依存関係

- ビルドにはPython 3とnumpy、scipy、opencv、cairocffi、gcc、asarが必要とREADMEに記載されています。人物の学習手順にはjaxも必要です。

## 実行条件

- README記載のビルド手順は約1分です。`./build.sh`でビルドし、`./build.sh asm`では再アセンブルのみを行います。作者はsnes9xとbsnesのコアでフレームや各シーンの値を照合したと報告していますが、実機では試していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの条件を用意してリポジトリのルートで`./build.sh`を実行します。asarの場所を指定する場合は`ASAR=path/to/asar`を設定します。学習・モデリングは別工程で、関連ファイルは`cloth/`、`motion/`、`photogrammetry/`、`face/`にあります。

## 変更履歴

- 2026-12-27: 初回登録
