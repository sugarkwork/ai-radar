---
name: "deja-vu"
genre: "coding-agent"
url: "https://github.com/vshulcz/deja-vu"
repo: "vshulcz/deja-vu"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は対応対象を43 coding agentsとする一方、公式READMEは53 coding agentsとしている。 READMEに記載された性能値や機能の実用性・再現性は独立確認していない。投稿文は対応エージェント数を43、READMEは53としており、対象数の説明に食い違いがある。"
stars: 1743
forks: 202
open_issues: 11
size_kb: 64684
language: "Go"
created: "2026-07-14"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120788687973687654"]
fetched_at: "2026-12-06T00:22:00.642856+00:00"
---

# deja-vu

## 出来ること

- READMEは、ディスク上のcoding agent履歴をローカルで検索し、エージェント間でgoalや判断、作業中の内容を引き継ぐCLIとして説明している。`deja restore <file>`で記録された編集範囲を復元し、`deja blame <file>:<line>`で行を書いた、または置き換えたセッションを調べる例も示している。これらはREADMEに記載された機能説明で、独立した実機検証結果ではない。

## 目的・背景

- READMEは、coding agentがローカルに保存する会話履歴を既存ファイルから索引化し、APIキーやLLM呼び出しなしで過去の作業を検索・再利用する目的を掲げている。

## 依存関係

- READMEはGo製の単一バイナリと説明している。履歴は各agentのローカル保存先から読み、索引を`~/.cache/deja`に作成すると記載。個別の依存関係や対応環境の詳細は、ここに添付されたREADME抜粋だけでは確認できない。

## 実行条件

- README記載の導入例は `npx @vshulcz/deja-vu install --auto`、または `curl -fsSL https://raw.githubusercontent.com/vshulcz/deja-vu/main/install.sh | sh && deja install --auto`。READMEは検出されたagentへの設定も説明している。実際のインストールや動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、導入後に `deja "jwt refresh token"` で検索、`deja handoff --to codex` で引き継ぎ、`deja restore internal/auth/jwt.go` で編集を復元、`deja blame internal/auth/jwt.go:42` で行の由来を調べる。コマンド例はREADME記載であり、実行確認済みではない。

## 変更履歴

- 2026-12-06: 初回登録
