---
name: "pi-condense"
genre: "coding-agent"
url: "https://github.com/jjuraszek/pi-condense"
repo: "jjuraszek/pi-condense"
license: "MIT"
stars: 28
language: "TypeScript"
created: "2026-05-26"
updated: "2026-12-16"
forks: 7
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 49
size_kb: 2716
archived: false
flags: ["unverified"]
risk_notes: "READMEは実際の節約量や対応する実行環境・Piのバージョンを明記していません。コストや小型モデルを長く使えるという効果はREADMEにある作者の説明で、独立実測ではありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138168389990334577"]
fetched_at: "2026-12-31T12:31:18.932228+00:00"
---

# pi-condense

## 出来ること

- 完了したツール呼び出しの出力を短い要約に置き換え、元の出力はセッションファイルに保持して参照から取得できる、とREADMEは説明しています。`context_tree_query`で要約された元データを呼び戻せます。

## 目的・背景

- READMEによると、長いエージェントセッションでツール出力がコンテキストに蓄積し、後続リクエストのコスト増加やプロンプトキャッシュへの影響につながることを課題としています。要約するタイミングを作業単位にまとめ、キャッシュへの影響を抑える設計だと作者は説明しています。節約量の独立測定はREADMEにありません。

## 依存関係

- Pi coding-agentの拡張です。要約モデルの指定例として`openai/gpt-4.1-mini`が示されています。

## 実行条件

- READMEはOS、Node.js、Piの対応バージョンを記載していません。単一プロンプトのヘッドレス実行では返信後のflushを行わないなど、UIの有無や実行形態による挙動の違いが説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pi install npm:pi-condense`で導入し、Pi内で`/pruner on`、`/pruner model openai/gpt-4.1-mini`、`/pruner status`を実行します。

## 変更履歴

- 2026-12-31: 初回登録
