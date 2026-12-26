---
name: "Inkling 2 Mini Uncensored: abliteration手法とベンチマーク、API利用手順"
genre: "article"
url: "https://openuncensored.com/blog/inkling-2-mini-uncensored"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "記事記載のベンチマークと手法の効果はOpenUncensoredによる報告で、独立した再現確認はしていない。少数のプロンプトによる評価には著者自身がばらつきへの注意を記載している。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2123966973172428928"]
fetched_at: "2026-12-26T08:10:02.904728+00:00"
---

# Inkling 2 Mini Uncensored: abliteration手法とベンチマーク、API利用手順

## テーマ

- OpenUncensoredがInkling 2 Miniに行ったabliteration（拒否応答に関わる方向を特定し、モデル重みを編集する手法）の手順と、同社が報告する評価結果、OpenAI互換APIの呼び出し例を解説する記事。

## 著者の主張

- 著者は、拒否方向をthinking on/offそれぞれで調査し、後半の層から方向を取り、attentionのみを編集したうえで、3回実行されるループ層では編集強度を下げたと説明している。著者報告では、公開重みに対する32件の有害プロンプト評価で拒否が32件から0件になり、MMLUは元モデル78.95%、編集版79.47%。APIのcurl例とPython OpenAI SDK例も記載されている。これらの数値と効果は著者による報告。

## 裏取り・注意点

- 記事本文に日付（2026-11-20）、編集手順、評価条件の概要、API例が掲載されていることを確認。著者は一部評価が32〜80プロンプトであり、数件の差はノイズとして扱うよう記している。記載された手法やベンチマークの独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [OpenUncensored記事](https://openuncensored.com/blog/inkling-2-mini-uncensored)

## 変更履歴

- 2026-12-26: 初回登録
