---
name: "Techmeme: Meta、Muse Realtime Voiceを開発者向けAPIで提供"
genre: "article"
url: "https://www.techmeme.com/261217/p49#a261217p49"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "Techmeme記事本文は概要で、具体的な実装手順はMeta公式ガイドに掲載されている。料金は公式資料に音声セッション時間あたり$0.02と委譲先モデル等の別料金の記載がある。無料枠、アカウントやAPIキーの取得条件、カード要否は今回確認した資料からは不明。記事中の順位・ベンチマーク比較は独立検証していない。"
type: "article"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/DanteMMartin/status/2133699549831258321"]
fetched_at: "2026-12-18T00:28:22.392221+00:00"
---

# Techmeme: Meta、Muse Realtime Voiceを開発者向けAPIで提供

## テーマ

- Metaの音声対話モデル Muse Realtime Voice を開発者向けに提供するというニュースの概要。TechmemeはThe New Stackの記事と、Meta AI Researchなどの関連資料を案内している。

## 著者の主張

- Techmeme掲載の要約は、モデルがMuseを支える音声モデルで、Meta APIから利用できると紹介し、Artificial AnalysisのSpeech to Speech Indexで5位と記している。順位や性能比較はTechmemeの紹介内容であり、独立した実測としては扱わない。

## 裏取り・注意点

- Meta公式ガイドでは、1会話につき1本のWebSocketを開き、最初のJSONフレームでキー・モデル・セッション設定を送り、input_audio_buffer.appendイベントで音声を入力し、response.output_audio.deltaの音声チャンクを再生する手順を説明している。公式資料によると対応言語は11言語（英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、中国語〔Mandarin〕、日本語、韓国語、ヒンディー語、マレー語）。公式発表の料金はセッション時間1分あたり$0.02で、委譲による推論トークン等は別料金。これらは公式資料の記載であり、この候補記事やモデルの実動作を独立検証した結果ではない。

対応言語: Muse Realtime Voiceの音声対話は英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、中国語（Mandarin）、日本語、韓国語、ヒンディー語、マレー語の11言語に対応するとMeta公式ガイドに記載。（出典: https://dev.meta.ai/docs/muse-realtime-voice?project_id=1082575054202150&team_id=2306091636825706）
日本語対応: 日本語の音声対話に対応するとMeta公式ガイドが明記。モデル版や設定による追加条件は同資料の確認範囲では見当たらない。（出典: https://dev.meta.ai/docs/muse-realtime-voice?project_id=1082575054202150&team_id=2306091636825706）

## 出典

- 対象記事: https://www.techmeme.com/261217/p49#a261217p49
Meta公式発表: https://dev.meta.ai/resources/blog/introducing-muse-realtime-voice?project_id=1775916636764246
Meta公式ガイド: https://dev.meta.ai/docs/muse-realtime-voice?project_id=1082575054202150&team_id=2306091636825706

## 変更履歴

- 2026-12-18: 初回登録
