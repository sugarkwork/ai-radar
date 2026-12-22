---
name: "AFT"
genre: "coding-agent"
url: "https://github.com/cortexkit/aft"
flags: ["unverified"]
risk_notes: "投稿にある30言語対応と完全なベンチマークの公開状況は添付READMEでは確認できない。安定性やトークン削減の定量的効果も未確認。"
repo: "cortexkit/aft"
stars: 357
forks: 51
open_issues: 70
size_kb: 211208
language: "Rust"
created: "2026-03-15"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134805425216475367"]
fetched_at: "2026-12-21T07:31:53.902015+00:00"
---

# AFT

## 出来ること

- OpenCode、Pi、OMP向けにコードの構造表示、シンボル検索、呼び出し関係の追跡、関数名による編集、リファクタリングを提供する。READMEによれば、バックグラウンド処理、PTY、出力圧縮、変更のバックアップと取り消しにも対応する。

## 目的・背景

- コーディングエージェントによるファイル全体の読み込みや行番号に依存した編集の問題を減らすことを目的とする。著者は生産性向上とトークン使用量削減を掲げている。

## 依存関係

- Rust製バイナリと各ホスト向けアダプターを使用する。OpenCodeは @cortexkit/aft-opencode、PiとOMPは @cortexkit/aft-pi を使用する。

## 実行条件

- READMEの手順では npx を使用する。初回起動時に対応バージョンの aft バイナリを探索し、見つからなければGitHub Releasesから取得する。指定するバイナリはプラグインと同じバージョンが必要。OS要件の詳細は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npx @cortexkit/aft@latest setup を実行する。
2. 次のエージェントセッションを開始する。
3. 特定のホストだけを設定する場合は --harness opencode、--harness pi、--harness omp のいずれかを指定する。

## 変更履歴

- 2026-12-22: 初回登録
