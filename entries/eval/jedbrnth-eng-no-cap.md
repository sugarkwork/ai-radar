---
name: "No Cap"
genre: "eval"
url: "https://github.com/jedbrnth-eng/no-cap"
repo: "jedbrnth-eng/no-cap"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-11-05"
updated: "2026-12-04"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 33
size_kb: 32516
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123265032553124275"]
fetched_at: "2026-12-24T18:29:33.112411+00:00"
---

# No Cap

## 出来ること

- Hermes Agentのプラグインとして、ツール結果をターンごとの台帳に記録し、最終返信の主張を照合して「NO CAP（結果が裏付け）」「CAP（結果と矛盾）」などの印を付ける。READMEでは、テスト集計、push参照、PR状態、HTTP状態などを記録対象として挙げている。strict modeでは、ファイルを編集したターンの未裏付け主張に対し、チェック実行を最大2回促す。

## 目的・背景

- エージェントが「テストはすべて通った」などと報告した際、実際のツール結果と食い違っていないかを示す。READMEは、これは正しさそのものではなく結果の記録との照合だと説明している。可視テストが通っても隠れたテストで失敗する例、CAPが付かない未裏付け主張、strict modeで修正率が上がらなかった評価なども記載されている。

## 依存関係

- Hermes Agentのプラグイン。READMEは追加モデルとネットワークを使わないと説明している。

## 実行条件

- READMEのCI記載はLinux、Python 3.11/3.12。インストール後は、フックを読み込むため実行中のセッションとgatewayを再起動する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド: `hermes plugins install jedbrnth-eng/no-cap --enable && hermes nocap doctor`。doctorの期待表示は `0 problems found.`。

## 変更履歴

- 2026-12-24: 初回登録
