---
name: "Fish Audio S2.1 Proの無料TTS APIを使う手順と利用条件"
genre: "tts-audio"
url: "https://fish.audio/blog/s2-1-pro-free-api/"
published: "2026-06-23"
flags: ["unverified"]
risk_notes: "記事が案内するs2.1-pro-freeの無料提供期限は2026-11-30。記事には2026年12月の更新でS3 Proとs3-pro-freeを推奨すると追記されており、2027-01-01時点の料金資料でもs3-pro-freeが無料枠として掲載され、s2.1-pro-freeは掲載されていない。S2.1の無料提供が現在も利用可能とは確認できない。記事記載のS2.1に関する機能・性能説明はFish Audioの主張であり、独立実測ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2126215753154404551"]
fetched_at: "2027-01-01T06:45:40.230078+00:00"
---

# Fish Audio S2.1 Proの無料TTS APIを使う手順と利用条件

## テーマ

- Fish Audio S2.1 Proの無料TTS APIについて、APIキー取得と既存API呼び出しの設定方法、無料枠の条件を説明する公式記事。

## 著者の主張

- 記事は、Fish AudioのAPIキーを取得し、POST https://api.fish.audio/v1/tts のリクエストヘッダーにmodel: s2.1-pro-freeを設定する手順をJavaScriptとPythonの例で示す。記事掲載の無料アクセス期限は2026年11月30日までで、Fair Use Policyの対象、ハードな文字数上限なし、SLAおよび遅延保証なし、リクエストがモデル品質改善に使われる可能性ありとしている。一部商用利用に制限があり、ARRが100万米ドルを超える製品は事前連絡が必要とも記載。83言語対応と日本語対応、性能値は記事におけるFish Audioの説明。

## 裏取り・注意点

- 記事本文に具体的なAPI手順があることを確認した。記事には2026年12月の更新としてS3 Proを推奨し、無料モデル名をs3-pro-freeとする記載が追加されている。確認時点の公式料金資料はs3-pro-freeを$0.00/M UTF-8 bytes、s3-proを$15.00/M UTF-8 bytesと掲載し、s2.1-pro-freeは掲載していない。したがって記事のS2.1無料提供告知は期限切れで、現在の提供状況を示す案内としては扱えない。APIキーが必要。記事は「No credit card」と記載するが、現行のS3無料枠でカード登録が必要かはこの記事と照合した料金資料から確定できない。記事にある言語対応、性能、効果は著者側の説明であり、独立検証ではない。

対応言語: 記事はS2.1 Proが83言語に対応すると記載。記事中に全言語の一覧はない。（出典: https://fish.audio/blog/s2-1-pro-free-api/）
日本語対応: 記事によればS2.1 ProのTTS出力は日本語に対応。（出典: https://fish.audio/blog/s2-1-pro-free-api/）

## 出典

- Fish Audio公式記事（公開日と手順、S2.1無料提供条件）: https://fish.audio/blog/s2-1-pro-free-api/ 。Fish Audio公式Pricing & Rate Limits（確認時点の料金表）: https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits

## 変更履歴

- 2027-01-01: 初回登録
