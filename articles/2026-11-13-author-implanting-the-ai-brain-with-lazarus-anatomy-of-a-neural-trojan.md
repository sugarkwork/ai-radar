---
name: "Implanting the AI Brain with Lazarus: Anatomy of a Neural Trojan"
genre: "article"
url: "https://int8.io/implanting-ai-with-lazarus/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "unverified。記事の手法説明と著者による実行報告は、この記事で独立に再現・検証された結果を意味しない。実用性・再現性は未確認。著者は約20分の学習と自作例に言及しているが、記事中にその実験の完全な再現手順や検証条件は示されていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122284406945509527"]
fetched_at: "2026-12-21T22:02:17.303396+00:00"
---

# Implanting the AI Brain with Lazarus: Anatomy of a Neural Trojan

## テーマ

- LLMの休眠ニューロンを利用したバックドア手法「Lazarus」の技術解説。対象は記事であり、記事内で例に使われるモデルや参照論文そのものではない。

## 著者の主張

- 著者はQwen2.5-7B-Instructを例に、活性値をもとに休眠ニューロンを選ぶ考え方と、選んだニューロンの重みだけを対象にするLazarus SGDの損失設計を説明する。説明では、トリガーに対するペイロード学習、通常入力での元モデルとのKL差、休眠ニューロンの活性化抑制、トリガーに似た入力での漏洩抑制を組み合わせる。約20分の学習を自分で行ったとも述べる。これらは記事著者の説明・報告である。

## 裏取り・注意点

- Microsoft Researchの紹介記事とarXiv論文もLazarusの研究内容を説明しているが、Int8記事の特定の実行例や学習時間を独立に検証する根拠ではない。Microsoft記事は研究者らの発見・報告として、休眠ニューロンの編集によるバックドアとモデル出所・重み完全性の重要性を記す。記事に記載された手順・効果は出典付きの技術解説として掲載し、実用性・再現性が確認済みであるとは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（公開日表示: 2026-11-13）: https://int8.io/implanting-ai-with-lazarus/\nMicrosoft Researchの研究紹介: https://www.microsoft.com/en-us/research/blog/lazare-veni-foras-reprogramming-dormant-neurons-to-backdoor-ai-agents/\narXiv論文: https://arxiv.org/abs/2611.15118

## 変更履歴

- 2026-12-22: 初回登録
