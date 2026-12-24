---
name: "Introducing advanced tool use on the Claude Developer Platform"
genre: "article"
url: "https://www.anthropic.com/research/advanced-tool-use"
published: "2025-11-24"
flags: ["unverified"]
risk_notes: "効果・精度の数値はAnthropicによる内部テストの報告であり、独立検証された結果ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:27:18.339894+00:00"
---

# Introducing advanced tool use on the Claude Developer Platform

## テーマ

- Claude向けの高度なツール利用機能として、ツールのオンデマンド検索、コード実行環境からのプログラム的なツール呼び出し、ツール呼び出し例の提示を説明する。

## 著者の主張

- Anthropicは、Tool Search Toolが多数のツール定義によるコンテキスト消費を減らし、Programmatic Tool Callingが中間結果をモデルのコンテキストに入れず複数ツールをコードで処理でき、Tool Use Examplesがパラメータ利用の曖昧さを補えると説明している。記事にはトークン使用量や内部評価の改善値もあるが、いずれもAnthropicの報告値。

## 裏取り・注意点

- 公式記事には、defer_loading、allowed_callers、input_examplesを使う設定例、Pythonによる複数ツールのオーケストレーション例、機能を使う場面と向かない場面が記載されている。実装・効果の独立検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Introducing advanced tool use on the Claude Developer Platform」。

## 変更履歴

- 2026-12-24: 初回登録
