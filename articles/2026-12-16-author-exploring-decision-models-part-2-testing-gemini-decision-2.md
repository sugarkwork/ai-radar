---
name: "Exploring Decision Models, Part 2: Testing Gemini Decision 2"
genre: "article"
url: "https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "著者の実験結果の再現性は未確認。評価データ全体や実行コードは記事本文では確認できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ahab_developer/status/2133452681427705928"]
fetched_at: "2026-12-25T08:18:18.187817+00:00"
---

# Exploring Decision Models, Part 2: Testing Gemini Decision 2

## テーマ

- Patrick Kelly が Gemini Decision 2 を動画のテイク選別、UI の画像検査、長いコーディング会話の絞り込みに試した技術記事。

## 著者の主張

- 29分の動画から音声と文字起こしを抽出し、無音区間で200クリップに分割。録音全体を共有入力に置き、各クリップを採用候補・差し替え済み・埋め草・ウォームアップに分類する質問をまとめて送った。著者によれば応答は2.4秒、費用は1セント未満。UI画像検査では閾値調整後に33件中32件を検出し、誤検出もあったという。

## 裏取り・注意点

- 記事では各質問は共有入力と自身の文面を参照でき、他の質問や回答は参照できないと説明している。複数テイクを比較する場合は全体を共有入力に含める。数値は著者の報告であり、独立実測ではない。速度・費用の比較は入力やキャッシュ条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- DEV Community の Patrick Kelly による記事。著者サイトの同題記事にも公開日と実験内容を確認した。https://www.patrickjohnkelly.com/posts/exploring-decision-models-part-2

## 変更履歴

- 2026-12-25: 初回登録
