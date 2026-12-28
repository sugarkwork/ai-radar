---
name: "What I learned implementing local AI for a AAA game"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yetatc/what_i_learned_implementing_local_ai_for_a_aaa/"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "技術内容と性能・効果は投稿者の報告で、独立した再現確認はない。投稿者は自由会話でNPCが矛盾したり不自然な発言をしたりする問題が残ったとも述べている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130498931037520100"]
fetched_at: "2026-12-28T20:23:41.658929+00:00"
---

# What I learned implementing local AI for a AAA game

## テーマ

- Kingdom Come IIのファンメイドModにローカルAIを組み込み、NPCとの音声・テキスト会話を実装した際の開発上の知見。

## 著者の主張

- 投稿者によると、ゲームとGPUを共有する構成では安定動作を得られず、テストしたPCではCPUを使う構成が実用になった。TTSは初回音声までの遅延と求める声の抑揚が課題で、投稿者はQwen3-TTSを試した後、CPUでより速いとしてGradium Phononを採用したという。会話ではキャラクターの矛盾や設定外の作話が問題になり、世界設定の共通部分を起動時にprefill cacheへ置き、NPCに近づいた時点で人物別情報を先行prefillする方法を使った。また、FAQとsentence embeddingsで質問を照合し、NPCごとの知識範囲外やFAQにない事実質問には「知らない」と返す構成を説明している。性能や改善効果は投稿者の経験・評価として述べられている。

## 裏取り・注意点

- 本文には構成上の具体例と実装判断があるが、第三者による再現試験や比較測定は確認していない。投稿者自身、自由会話では不自然な発言が残り、より大きなモデルでも記憶・整合性の問題が解決しなかったと報告している。記事末尾で関連コードのGitHubリポジトリを案内しているが、この記事の手順・所感とリポジトリの仕様や動作確認は区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://www.reddit.com/r/LocalLLaMA/comments/1yetatc/what_i_learned_implementing_local_ai_for_a_aaa/) ／ [記事が案内するGitHubリポジトリ](https://github.com/moonshine-ai/moonshine-kcd2-ai)

## 変更履歴

- 2026-12-28: 初回登録
