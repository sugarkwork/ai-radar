---
name: "Quantifying infrastructure noise in agentic coding evals"
genre: "article"
url: "https://www.anthropic.com/research/infrastructure-noise"
published: "2026-02-05"
flags: ["unverified"]
risk_notes: "実験結果と推奨は記事中でAnthropicが報告したもの。Claude以外のモデルでも同じ傾向があるとの記述は、記事自身が厳密には検証していないとしている。独立再現および実用上の再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:47.815757+00:00"
---

# Quantifying infrastructure noise in agentic coding evals

## テーマ

- エージェント型コーディング評価のスコアが、モデルの能力だけでなく、コンテナの資源割当や強制上限などの実行環境にも左右される問題。

## 著者の主張

- AnthropicはTerminal-Bench 2.0で資源設定を変えた実験を報告し、厳しい上限では一時的な資源超過による失敗が増え、余裕を増やすとインフラエラーが減ったと述べている。一方、約3倍を超える資源では、より重い手法を実行できるため成功率自体も上がり、評価対象が変わりうるという。記事は、タスクごとに保証する資源量とコンテナを終了する上限の両方を定め、下限と上限でのスコア差がノイズ範囲に収まるよう調整することを推奨している。

## 裏取り・注意点

- 記事本文と公開日をAnthropicの一次資料で確認。実験条件・数値・推奨は著者側の報告として扱う。記事はTerminal-Bench 2.0とSWE-benchでの実験を説明しているが、本登録では独立再現を確認していない。Claude以外への一般化は厳密に検証していないと記事中に明記されている。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “Quantifying infrastructure noise in agentic coding evals” — https://www.anthropic.com/research/infrastructure-noise

## 変更履歴

- 2026-12-24: 初回登録
