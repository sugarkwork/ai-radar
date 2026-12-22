---
name: "How we built Intelligent UI in ChatGPT"
genre: "article"
url: "https://openai.com/index/how-we-built-intelligent-ui/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事はOpenAIによる自社システムの説明。実装や報告された効果の独立検証、第三者による再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/x_autonomy/status/2134356349618110848"]
fetched_at: "2026-12-21T18:15:52.925374+00:00"
---

# How we built Intelligent UI in ChatGPT

## テーマ

- ChatGPTの回答を、質問に応じて視覚的・対話的なインターフェースにするIntelligent UIの設計と応答スタックについて、OpenAIの技術スタッフが説明する記事。

## 著者の主張

- 著者は、Markdown・JSX・JavaScriptと独自コンポーネントを組み合わせたMDX風の応答形式を採用し、サーバー側コンパイラがモデル出力をJavaScriptプログラムに変換、クライアントランタイムが状態と操作を扱い、プラットフォーム固有レンダラーが画面に描画すると説明している。モデル作成コードはサンドボックス内で実行し、限定APIを通じて操作する設計だという。ストリーミング中にタグを自動補完して部分表示し、JavaScriptブロックを区切って操作可能な部分を早く提示する方法も記載。著者は、初期負荷テストでサーバーCPU使用量が2倍超になった後、Codexエージェントを使った最適化により、公開時には追加CPUコストを低い一桁パーセントに抑えたと報告している。これらは記事内の著者による説明・報告であり、独立実測ではない。

## 裏取り・注意点

- 記事に記載された設計上の手法・構成は、記事そのものを一次資料として確認。記事は社内システムの実装説明で、公開された実装手順や第三者が再現できる配布物は確認できていない。性能値や安全性に関する記述はOpenAIの報告として扱い、独立検証済みの事実とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI, “How we built Intelligent UI in ChatGPT” — https://openai.com/index/how-we-built-intelligent-ui/

## 変更履歴

- 2026-12-22: 初回登録
