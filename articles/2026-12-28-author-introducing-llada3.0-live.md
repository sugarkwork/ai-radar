---
name: "Introducing LLaDA3.0-Live"
genre: "article"
url: "https://www.inclusion-ai.org/LLaDA-Research/blog/llada3-live/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "記事の性能値と比較は著者による評価報告で、独立検証ではない。記事は「会話動態スコア全体でオープンソース最高」とは述べず、比較したオープンソースモデル中の最高平均と説明している。CPUのみでTalkerを動作させる主張はこの記事では確認できないため採録しない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/OLDPANN/status/2137873548370997700"]
fetched_at: "2026-12-31T21:15:04.216843+00:00"
---

# Introducing LLaDA3.0-Live

## テーマ

- LLaDA3.0-Liveの全二重音声対話、発話中の割り込み、バックグラウンドタスク委譲、自己投機デコード、ベンチマークを紹介する公式技術記事。

## 著者の主張

- 記事によると、モデルは中国語・英語向けで、Thinkerは7.9BパラメータのMoE、トークンごとの有効パラメータは1.3B。Talkerが80ミリ秒単位の音声フレームを出す間もThinkerは入力音声を受け取り続け、発話権を譲るとサーバーが合成を止め、クライアントが再生待ち音声を破棄する。バックグラウンドのツール要求を音声ストリームから分け、結果の要約を後続の発話に戻す構成や、ブロック拡散で草稿を作り自己回帰経路で検証する方式も説明されている。著者報告の評価値は、AA Conversational Dynamics 94.3（休止92、ターン交替97、割り込み91、相づち97）、Full-Duplex-Bench v3 Pass@1の最高値53.0%、割り込み開始から停止まで0.60秒、割り込み終了から次の返答まで0.99秒。著者は94.3を比較したオープンソースモデル中の最高平均と説明している。

## 裏取り・注意点

- 公式記事は1 GPU音声デモとAgent-Venusセットアップガイドを試用先として案内している。掲載された機能・評価・性能値は記事著者の説明または評価報告であり、独立測定ではない。本文の音声指示テストではピッチと話速の要求に従った一方、方言制御の成功率は58.4%と記載。記事で案内されたデモやセットアップの実用・再現性は本確認では未検証。

対応言語: 記事が示す音声対話モデルの対応言語は中国語と英語。（出典: https://www.inclusion-ai.org/LLaDA-Research/blog/llada3-live/）
日本語対応: 日本語音声対話への対応は記事に明記されておらず不明。（出典: https://www.inclusion-ai.org/LLaDA-Research/blog/llada3-live/）

## 出典

- 公式ブログ: https://www.inclusion-ai.org/LLaDA-Research/blog/llada3-live/

## 変更履歴

- 2026-12-31: 初回登録
