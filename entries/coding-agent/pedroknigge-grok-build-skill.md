---
name: "grok-build skill"
genre: "coding-agent"
url: "https://github.com/pedroknigge/grok-build-skill"
repo: "pedroknigge/grok-build-skill"
license: "MIT"
stars: 3
language: "Shell"
created: "2026-05-30"
updated: "2026-10-02"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 159
archived: false
flags: ["unverified"]
risk_notes: "README記載のCLI 1.0.48との互換性や画像・動画生成機能は、README上の説明として扱う。独立した実行確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2130934538960503098"]
fetched_at: "2026-12-28T03:47:09.417227+00:00"
---

# grok-build skill

## 出来ること

- Grok Build CLIをヘッドレスモードで使うためのエージェントスキルを提供する。READMEでは、CLI経由の画像・動画生成、コーディング委譲、JSON出力、利用量表示、セッション再開、ストリーミング出力などを案内している。Claude Code、Grok Build、Antigravity、Codex CLIなどへの導入方法も記載されている。

## 目的・背景

- エージェントからターミナル経由でGrok Build CLIを利用する手順と判断材料をまとめ、ネイティブのエージェント機能を使う場面も案内する。

## 依存関係

- README記載の前提は、PATH上で利用可能なGrok Build CLI 1.0.48と認証済みセッション。認証方法として `grok login`、`grok login --device-auth`、`grok login --oauth` が挙げられ、セッショントークンがない場合の代替として `XAI_API_KEY` に言及している。

## 実行条件

- READMEはCLI 1.0.48を対象版として記載し、ログイン済みのヘッドレス利用を主な流れとしている。導入先エージェントやプロジェクト条件に応じたインストール先を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリを取得して `./install.sh` を実行する。任意で `shasum -a 256 -c SHA256SUMS` によるチェックサム確認ができる。導入後は `grok login` などで認証し、例として `grok -p "/imagine ..." --always-approve` を使う。

## 変更履歴

- 2026-12-28: 初回登録
