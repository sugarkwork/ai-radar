---
name: "mightyCode"
genre: "coding-agent"
url: "https://github.com/shi3z/mightyCode"
repo: "shi3z/mightyCode"
license: "unknown"
stars: 116
language: "Python"
created: "2026-11-09"
updated: "2026-11-09"
forks: 8
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。EoCCの効果はAPIモデルで測定されたもので、ローカル9Bモデルでの効果は未検証。README記載の品質上の注意として、複雑なエージェント作業では実際のClaudeを大きく下回る。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/shi3z/status/2119627018748969376"]
fetched_at: "2026-11-23T01:13:58.894192+00:00"
---

# mightyCode

> 出典の確認日時: 2026-11-23 01:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Apple Silicon上のローカルMLXモデルをClaude Codeから利用する。READMEによると、Anthropic Messages API形式をOpenAI互換APIへ変換するプロキシがストリーミングとツール呼び出しに対応し、EoCCによる会話の圧縮とGuardによるツール呼び出しの検査を行う。画像入力には対応せず、画像は省略される。

## 目的・背景

- Claude CodeのリクエストをローカルのMLXモデルへつなぎ、Anthropic APIキーなしでローカル実行するための構成。READMEは、EoCCがコンテキスト超過時にモデル自身で再開用の要約を作ると説明している。その効果はAPIモデルで測定されたもので、ローカル9Bモデルでの効果は未検証。

## 依存関係

- README記載の依存要件はApple Silicon搭載Mac、uv、および別途インストールするClaude Code。モデルはREADME記載のDeepSeek-V4-Pro-Qwen3.5-9B-UNCENSORED-hereticを使用し、変換済みのMLX 4-bitモデルも案内されている。

## 実行条件

- macOSのApple Siliconが必要で、RAMは16 GB以上を推奨。変換中は約25 GBの空きディスク容量が必要で、変換元を削除した後は約5 GBとREADMEに記載。モデルの読み込みには初回数十秒かかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeとuvを用意し、READMEの手順に従って変換済みモデルを取得するか、リポジトリをcloneして`./setup.sh`を実行する。起動は`claude-local`。バックエンドはClaude Code終了後も動作するため、使用後は`claude-local stop`で停止する。

## 変更履歴

- 2026-12-05: 初回登録
