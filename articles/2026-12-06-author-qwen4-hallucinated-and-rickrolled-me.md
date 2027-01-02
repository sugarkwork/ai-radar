---
name: "Qwen4 hallucinated and rickrolled me..."
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1ye15ku/qwen4_hallucinated_and_rickrolled_me/"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "原因の説明と設定変更後の改善は投稿者の報告であり、独立検証されていない。投稿に対象バージョンや完全な設定手順はなく、他の環境での実用性・再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2129894802367905809"]
fetched_at: "2027-01-02T10:56:47.110888+00:00"
---

# Qwen4 hallucinated and rickrolled me...

## テーマ

- OpenWebUIとHermesを使ったQwen 4 35BのWeb検索で、YouTube動画のURLを誤って生成した事例と、投稿者が報告した履歴・テンプレート相互作用の調査結果。

## 著者の主張

- 投稿者によると、各ターンで過去のツール呼び出しや結果、思考ブロックが含まれないプレーンテキスト履歴が再入力され、中間の検索説明だけが履歴に残った。その結果、モデルが実際のweb_search呼び出しをせず検索を文章で演じた可能性があるという。投稿者はAPIサーバーの中間発話を無効にすると引き金が解消したと報告している。

## 裏取り・注意点

- 原因と改善は投稿者の調査報告で、会話ログ、完全な設定、対象バージョンは示されておらず、独立した再現確認はない。投稿本文には設定キーの具体名も書かれていない。Hermes公式コードには `display.interim_assistant_messages` がAPIサーバーの中間アシスタント発話コールバックを制御する処理があるが、この設定が投稿者の環境で原因を解消したことまでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿本文と公開日時は [Redditの投稿](https://www.reddit.com/r/LocalLLaMA/comments/1ye15ku/qwen4_hallucinated_and_rickrolled_me/) で確認。設定項目の役割は [Hermes公式APIサーバー実装](https://github.com/NousResearch/hermes-agent/blob/main/gateway/platforms/api_server.py) で照合。

## 変更履歴

- 2027-01-02: 初回登録
