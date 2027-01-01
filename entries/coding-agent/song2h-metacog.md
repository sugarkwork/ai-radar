---
name: "metacog"
genre: "coding-agent"
url: "https://github.com/song2h/metacog"
repo: "song2h/metacog"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-10-31"
updated: "2026-11-04"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 44
size_kb: 441
archived: false
flags: ["unverified"]
risk_notes: "効果・ベンチマーク値はREADME記載の作者報告であり、独立検証ではない。README自身もベンチマークケースを作者作成の回帰テストとして扱い、一般的な精度の主張ではないとしている。Codexへの常時インストールは未テストとREADMEに記載。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138892988046873027"]
fetched_at: "2027-01-01T12:13:11.331813+00:00"
---

# metacog

## 出来ること

- READMEによると、Claude Code、Muse Code、Codexのツールログを記録し、ターン終了時に最終報告の主要な主張を最大8件まで別モデル（Meta Muse Spark）で判定する。誤りと判定した場合は根拠付きでエージェントに差し戻し、1ターン最大2回まで再確認する。危険なコマンドや存在しないパッケージのガード、通信先の記録、セッションダッシュボードも備える。デプロイ後の再確認はオプション。

## 目的・背景

- エージェントが「完了」と報告しても、テストのスキップやデプロイ後の障害などで報告が実態と食い違う問題に対し、ツールログおよび任意の再確認結果から報告内容を点検することを目的とする。

## 依存関係

- Python 3.10以上、標準ライブラリのみ。主張判定にはMeta Model APIキーが必要。READMEではキーなしでもセッション記録・ガード・ダッシュボードが動作し、主張チェックは警告のみになるとしている。

## 実行条件

- README記載の対応エージェントはClaude Code、Muse Code、Codex。1セッションだけ試す場合は `uv tool install git+https://github.com/song2h/metacog` の後に `metacog wrap claude`、`metacog wrap muse` または `metacog wrap muse exec "fix the failing test"` を実行する。常時利用は `metacog install <agent>`。Codexの常時インストールはREADMEで未テストとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv tool install git+https://github.com/song2h/metacog`（または `pipx install git+https://github.com/song2h/metacog`）で導入する。
2. `metacog init` を実行し、主張チェックを使う場合はMeta Model APIキーを設定する。
3. 例として `metacog wrap claude` または `metacog wrap muse` で1セッション実行する。

## 変更履歴

- 2027-01-01: 初回登録
