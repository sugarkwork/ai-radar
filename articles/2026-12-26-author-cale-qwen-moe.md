---
name: "Cale開発者によるQwenのMoE削減実験"
genre: "article"
url: "https://the-decoder.com/researchers-strip-97-of-neurons-from-alibabas-qwen-model-and-find-its-reasoning-core-still-intact/"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "削減後モデルの能力に関する記述は記事が紹介する開発者側のテスト結果で、独立した再現・実測は確認していない。記事はCaleプロジェクトを初期段階とし、複数段階のWeb検索での失敗例も報告している。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136992059462471837"]
fetched_at: "2027-01-02T00:47:48.833395+00:00"
---

# Cale開発者によるQwenのMoE削減実験

## テーマ

- Cale開発者がQwenのMixture-of-Experts（MoE）構成を大幅に削減し、推論に関わる部分を残そうとした実験の紹介。

## 著者の主張

- 記事によると、開発者は約35BパラメータのQwenからMoEニューロンの約97%を除き、重みを数学的に調整して約2.99Bパラメータにした。記事は、縮小モデルが事実知識の一部を失う一方、論理パズル、表の結合、計算機を使った誤り訂正などを行えたという開発者側のテスト結果を伝えている。ニューロン選択の改善で再構成誤差が下がり、テストで扱える課題が増えたとも報告されている。

## 裏取り・注意点

- これらの能力・改善は記事が紹介する開発者のテスト結果であり、独立評価ではない。記事はプロジェクトを初期段階と説明し、複数段階のWeb検索で最後に計算機へ誤った式を入力した例を挙げる。Caleのコード公開先は記事中に示されるが、この登録ではコードを取得・実行していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Manuel Uth, The Decoder「Researchers strip 97% of neurons from Alibaba's Qwen model and find its reasoning core still intact」。記事本文と公開日を確認。

## 変更履歴

- 2027-01-02: 初回登録
