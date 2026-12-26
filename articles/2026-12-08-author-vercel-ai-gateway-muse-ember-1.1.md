---
name: "Vercel AI GatewayでMuse Ember 1.1を利用する公式告知"
genre: "article"
url: "https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "告知の無料提供期間は2026-12-15で終了。確認時点のモデルページでは通常料金として入力$0.07／100万トークン、出力$0.35／100万トークンとされ、無料枠対象外でAI Gateway Creditsが必要。投稿文の価格・移行に関する主張は告知の当初条件と現在のモデルページを区別して参照すること。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/xxbwxx888/status/2132319279735509169"]
fetched_at: "2026-12-26T19:27:50.565733+00:00"
---

# Vercel AI GatewayでMuse Ember 1.1を利用する公式告知

## テーマ

- Vercel AI GatewayでMetaのMuse Ember 1.1を呼び出す方法と、反復的なコーディング・エージェント作業での利用例を紹介する公式告知。

## 著者の主張

- Vercelは、Muse Ember 1.1をファイル読み取り、対象を絞った編集、テスト実行、CIトリアージ、逐次的なツール呼び出し、要約・情報抽出などに使える小型の実行モデルとして説明している。テキスト・画像・音声・動画を入力し、テキストを出力すると記載。大きな推論モデルが計画やレビューを担い、Emberが範囲を区切った作業を行うマルチモデル構成例も示す。推論強度はminimal、low、medium、high、xhigh、maxの6段階で、既定値はmax。利用時のモデル名はmeta/muse-ember-1.1。告知にはAI SDK等のAPI利用例と、最新版Vercel CLIで `npx vercel@latest ai-gateway setup` を実行してコーディングエージェントから選択する手順がある。

## 裏取り・注意点

- 公式告知は2026-12-08公開で、当初の無料提供最終日を2026-12-15と記載し、2026-12-16付の更新で無料期間終了後は標準料金になると案内している。現在の公式モデルページは無料枠対象外、AI Gateway Creditsが必要とし、入力$0.07／100万トークン、出力$0.35／100万トークンを掲載。無料期間の終了後に使う場合は、現行料金・クレジット条件を確認すること。これらは公式資料の記載であり、モデルの性能や投稿者が挙げた作業での有効性を独立に実測したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式告知「Muse Ember 1.1 now available on AI Gateway for free」および公式モデルページ「Muse Ember 1.1 API, Pricing & Playground」。

## 変更履歴

- 2026-12-26: 初回登録
