---
name: "Chariot-1: India's Sovereign AI Speaks 11 Languages and Fits on a Phone"
genre: "article"
url: "https://www.indianweb2.com/2026/11/chariot-1-indias-sovereign-ai-speaks-11.html"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "記事見出しの「11 languages」と「Fits on a Phone」は範囲に注意。MeitYの発表はTTSを英語とインドの10言語と説明する一方、開発元の2026-11-12付TTS発表は英語と11 Indic言語（ウルドゥー語を含む）を記載している。公式発表は複数サイズとスマートフォン等への展開可能性に触れるが、端末上での実行条件や実機動作は確認できていない。記事中の性能値・学習速度の改善値は報告値で、独立実測ではない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/indianweb2/status/2125893595819610616"]
fetched_at: "2026-12-31T08:35:48.823932+00:00"
---

# Chariot-1: India's Sovereign AI Speaks 11 Languages and Fits on a Phone

## テーマ

- Chariot-1のLLM・TTSと、IndicShift、Nested Training、Mixture of Vocabulariesという3つの研究手法を紹介する技術記事。

## 著者の主張

- 記事は、Chariot-1をインドで一から事前学習したLLMとTTSの組として説明し、LLMの規模や語彙・学習手法、計算効率、複数環境への展開について記述している。これらの効果や数値は記事および公式発表が報告する内容であり、独立した実測結果としては扱わない。

## 裏取り・注意点

- MeitYの公式発表は、LLMを総パラメータ110億・トークン当たり有効40億のMoEとし、107億、17億、7.45億の3サイズを記載。Nested Trainingについては単一の学習実行で3サイズを作り、別々に学習する場合との速度改善を報告している。記事の関連する構成説明は公式発表とおおむね整合する。IndicShiftのトークン削減や各手法の速度・性能向上は報告値で、評価条件や独立再現性の確認には限界がある。スマートフォンでの実行可能性は公式発表に展開先として記載があるが、実機動作や必要なハードウェア条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事の公開日と記事本文は対象URLで確認。モデル構成・言語数・研究手法の照合にはMeitYの公式発表を参照。TTSの言語範囲の差異については開発元のTTS発表も参照。

## 変更履歴

- 2026-12-31: 初回登録
