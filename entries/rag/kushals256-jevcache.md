---
name: "MorrowCache"
genre: "rag"
url: "https://github.com/kushals256/jevcache"
repo: "kushals256/jevcache"
flags: ["unverified"]
risk_notes: "速度・誤ヒット率の数値はREADME記載の単一の実行結果であり、他の環境での再現性や実用上の効果は未確認。"
stars: 24
forks: 0
open_issues: 0
size_kb: 24029
language: "TypeScript"
created: "2026-09-19"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 47
commit_cadence: "weekly"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132830748084212010"]
fetched_at: "2026-12-16T15:33:42.973707+00:00"
---

# MorrowCache

## 出来ること

- 公式READMEによると、OpenAI互換チャットAPIのローカルプロキシとして動作し、同一または言い換えられた質問への応答をキャッシュから返す。候補を選ぶ短縮リストと判定モデルを使い、判定が不確か・失敗・タイムアウトの場合は上流プロバイダーへ処理を続ける。ツール呼び出しは保存・再生せず、上流へ渡す。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、同じ質問やエージェントの再試行でモデルを再度呼び出すのを避けるローカルキャッシュとして説明している。作者は言い換え質問の速度と誤ヒット率のベンチマークを掲載しているが、誤ヒット率は100組での単一実行と明記されており、一般的な性能保証ではない。

## 依存関係

- README記載の最短起動にはNode 22.5以上と上流APIキーが必要。Jev判定器を使う場合はOpenRouter APIキーが必要とされる。ローカル判定器など別の選択肢もREADMEに記載されている。

## 実行条件

- READMEはOpenAI互換チャットAPIのクライアントでbaseURLをプロキシに向ける構成を案内している。デモ起動のコマンドは `npx @kushalicious/jevcache@latest start --demo`。デモにはNode 22.5以上と上流キーが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `npx @kushalicious/jevcache@latest start --demo` でプロキシのデモを起動する。READMEによると、MISSの後に言い換え質問のHITを試す。アプリへ組み込む場合は `npx @kushalicious/jevcache init` で設定するか、クライアントのbaseURLをプロキシに向ける。実用・再現性は未確認。

## 変更履歴

- 2026-12-16: 初回登録
