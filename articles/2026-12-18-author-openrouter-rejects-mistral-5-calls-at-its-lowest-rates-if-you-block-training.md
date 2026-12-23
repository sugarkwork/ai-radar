---
name: "OpenRouter rejects Mistral 5 calls at its lowest rates if you block training"
genre: "article"
url: "https://www.morrow.report/mistral-5-openrouter-lowest-rates-training-opt-out/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "404と応答の結果は記事著者による2026-12-18のテスト報告であり、独立再現は未確認。記事の手順はChat Completions APIへ「Reply with just the word OK.」を送り、provider.max_price.prompt と provider.max_price.completion にContributor料金を指定してから高い料金ペアを試すもの。OpenRouter公式ページではContributorと通常ルートの料金差を確認できるが、この設定での404や学習利用条件との因果関係までは確認できていない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/gdrpaul/status/2134070978892165413"]
fetched_at: "2026-12-23T03:12:16.760729+00:00"
---

# OpenRouter rejects Mistral 5 calls at its lowest rates if you block training

## テーマ

- OpenRouterでMistral 5 Nano/Flashを使う際のContributor料金、プロンプト学習拒否設定、料金上限によるAPIエラーについて扱う記事。

## 著者の主張

- 著者は2026年12月18日のテストで、学習を拒否する設定にしたAPIキーからContributorの開始料金に上限を設定してNanoとFlashを呼び出すと404となり、上限を開始料金の25%増にすると両モデルが応答したと報告している。著者の提示する再現手順は、OpenRouter Chat Completions APIへ「Reply with just the word OK.」を送信し、provider.max_price の prompt と completion にContributor料金を設定した後、高い料金ペアを試すもの。これは著者の報告であり、独立した実測結果ではない。

## 裏取り・注意点

- OpenRouterのモデルページでは、Mistral 5 NanoのContributorルートが入力 $0.042/百万トークン・出力 $0.12、通常のMistralルートが $0.0525・$0.15と表示されている。FlashはContributorが $0.084・$0.24、通常ルートが $0.105・$0.30。Mistral公式の公開時料金はNano $0.105/$0.30、Flash $0.21/$0.60で、記事の「通常ルートも公開時のMistral料金の半額」という説明と一致する。料金は確認時点の表示であり変更される可能性がある。公式資料からは、学習拒否設定によってこの特定の料金上限が404になることまでは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と再現手順: https://www.morrow.report/mistral-5-openrouter-lowest-rates-training-opt-out/
OpenRouter Mistral 5 Nano料金・ルート: https://openrouter.ai/mistralai/mistral-5-nano
OpenRouter Mistral 5 Flash料金・ルート: https://openrouter.ai/mistralai/mistral-5-flash
Mistral公式リリース・API料金: https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview/

## 変更履歴

- 2026-12-23: 初回登録
