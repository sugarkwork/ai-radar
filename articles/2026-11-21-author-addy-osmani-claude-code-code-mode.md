---
name: "Addy Osmani：Claude Codeの実験機能「Code Mode」紹介"
genre: "coding-agent"
url: "https://x.com/addyosmani/status/2124229492248019362"
published: "2026-11-21"
flags: ["unverified"]
risk_notes: "投稿者は速度とコンテキスト効率の改善を述べているが、投稿および公式ドキュメントには独立した性能測定値は示されていない。公式ドキュメントでは現行要件としてClaude Codeのバージョン、利用可能なモデル、実行環境などが列挙されており、投稿時点の案内だけでは現在の利用条件を満たすか判断できない。実用上の効果は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124322062726578637"]
fetched_at: "2026-12-26T18:31:01.607573+00:00"
---

# Addy Osmani：Claude Codeの実験機能「Code Mode」紹介

## テーマ

- Addy OsmaniがClaude Codeの実験機能Code Modeを紹介する投稿。ClaudeがJavaScriptを書いて複数のツール呼び出しをまとめ、並列実行や出力の選別を行う仕組みと有効化方法を説明している。

## 著者の主張

- 投稿者は、複数段階の作業で速度とコンテキスト効率を改善できると説明し、大量の検索結果を絞り込む場合や、多数のファイルに同じ変更を行う場合を例に挙げている。投稿では `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude` で有効化できると案内している。これは投稿者の説明であり、独立した性能測定結果ではない。

## 裏取り・注意点

- Anthropicの公式ドキュメントは、Code Modeを実験的機能として説明し、JavaScriptから複数のツール呼び出しを並列実行したり、結果を次の呼び出しに渡したり、Claudeに返す出力を絞ったりできるとしている。利用例として複数ファイルにまたがる変更、検索結果のフィルタリング、独立したコマンドの同時実行を挙げ、同じ環境変数による有効化手順も掲載している。現行ドキュメントにはClaude Codeのバージョン、モデル、アカウントまたはプロバイダー、対話型ターミナルなどの要件と制限がある。バックグラウンド実行はautoまたはbypassPermissionsモードで最大2時間と記載され、権限ルールやフックによる制御についても説明されている。機能の説明と手順は一次資料で確認できたが、速度やコンテキスト削減の大きさは独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Addy Osmaniの投稿（2026-11-21）: https://x.com/addyosmani/status/2124229492248019362
Anthropic公式Claude Codeドキュメント「Run tool calls from code with Code Mode」: https://code.claude.com/docs/en/code-mode

## 変更履歴

- 2026-12-26: 初回登録
