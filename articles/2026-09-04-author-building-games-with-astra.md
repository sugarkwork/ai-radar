---
name: "Building games with Astra"
genre: "article"
url: "https://developers.openai.com/blog/how-to-build-games-with-astra"
published: "2026-09-04"
flags: ["unverified"]
risk_notes: "効果や測定値は記事著者による報告で、独立した再現・検証は未確認。掲載されたフレーム間隔の比較はheadless ChromiumとSwiftShaderによる過去の船モデルのテスト環境の値であり、実機GPUの性能を示さない。記事中のゲームや手順の実用性・再現性も未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134252379726135548"]
fetched_at: "2026-12-21T22:11:54.252674+00:00"
---

# Building games with Astra

## テーマ

- Astraを使ったブラウザーゲーム制作の事例と、構想・実装・テスト・調整を進める方法。記事ではVoid Explorerを中心に、プロシージャルな惑星や地形、継続的な宇宙から地表への移動、プレイヤー船などを扱う。

## 著者の主張

- 著者は、まずプレイヤー体験と制約を具体的に伝え、画像でアート方針を定めた後、Astraに実装案を出させて反復したと説明する。検証用には、状態や性能値を取得できるJavaScriptインターフェース、再利用できる名前付きテストシーン、Playwrightのブラウザーテストを用意する。問題が起きたら再現し、スクリーンショットと状態を調べ、関連コードを追って修正し、同じチェックを再実行する。記事は、着陸などの一連の操作を実際のコントロールで検証するテストと、特定シーンから始めるテストを区別している。

## 裏取り・注意点

- 公式記事に、テスト構成や反復手順、実装上の工夫が具体的に記載されているため、手順の出典はこの記事自体。Three.js、TypeScript、Vite、Web Workers、Vitest、Playwrightなどは記事が述べる採用技術であり、記事に含まれるツールの手順を掲載する場合も対象はこの記事。性能・作業削減の数値や効果は著者が説明する測定・報告で、独立実測ではない。記事内でも一部の測定は特定の制御シミュレーションやheadless ChromiumとSwiftShaderに限られ、実機GPUのフレームレートを示さないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI Developers公式ブログ『Building games with Astra』。著者: Thomas Ricouard。

## 変更履歴

- 2026-12-22: 初回登録
