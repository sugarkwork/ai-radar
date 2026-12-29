---
name: "Beating Neural Nets with Code"
genre: "eval"
url: "https://github.com/Trinkle23897/beating-neural-nets"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスと利用条件は確認できない。各実験の詳細な再実行条件は添付READMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Trinkle23897/beating-neural-nets"
stars: 204
forks: 12
open_issues: 11
size_kb: 52257
language: "HTML"
created: "2026-12-24"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/NFT_Chen/status/2137966486446895532"]
fetched_at: "2026-12-29T21:45:52.569254+00:00"
---

# Beating Neural Nets with Code

## 出来ること

- Atari、MuJoCo、囲碁、ImageNetなどの実験資料と記録済み結果を参照できる。READMEには、記録された数値の検算と囲碁の棋譜再生用コマンドが示されている。スコアは作者が保存した観測結果であり、独立した実測ではない。

## 目的・背景

- コーディングエージェントが囲碁の方策を作れるか、ニューラルネットワークなしでImageNetの分類器を作れるかを扱う記事の関連資料。READMEによれば、付録では測定値の再集計、固定方策の実行、再学習を区別している。

## 依存関係

- READMEによれば、掲載された検算と棋譜再生にはPythonの標準ライブラリと記録済み結果を使う。AtariとMuJoCoのスクリプトはEnvPool 1.4.0から方策を直接読み込む。重みなどの大きなファイルにはGit LFSを使う。

## 実行条件

- READMEは検算と棋譜再生にPython 3.12を指定している。第三者のデータセット、ROM、対戦相手の実行ファイルはリポジトリに含まれない。各実験を再実行するための詳細条件は添付READMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 記事と付録はローカルのindex.htmlから参照できる。READMEに掲載された確認手順は、取得済みのリポジトリでPython 3.12を使い `python3 verify.py`、続いて `python3 go/replay.py` を実行するもの。実機での実行は確認していない。

## 変更履歴

- 2026-12-29: 初回登録
