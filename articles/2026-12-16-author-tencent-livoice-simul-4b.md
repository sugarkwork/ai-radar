---
name: "Tencent LIVoice-Simul-4B：日英中韓のストリーミング音声同時通訳を整理"
genre: "tts-audio"
url: "https://make-profit.net/2026/12/16/genai-lab-213-tencent-livoice-simul-4b-dec-15-streaming-speech-to-speech-simultaneous-translation-ja-en-zh-ko-10-directions-source-voice-24khz-qwen3-5-4b-thinker-0-6b-talker-voxtral-cosyvoice3-one-14g/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事ページは公開日を2026-12-16、更新日を2026-12-17と表示。公式モデルカードでは10方向、24kHz出力、約14GBの重み、アクセス承認が必要なgated配布、Apache-2.0およびEU内利用対象外の条件を確認。比較性能は公式評価の特定条件に基づき、比較系との遅延計測条件は同一ではない。記事のローカル実行・性能は筆者未実測。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132956007513063868"]
fetched_at: "2026-12-26T07:29:50.106325+00:00"
---

# Tencent LIVoice-Simul-4B：日英中韓のストリーミング音声同時通訳を整理

## テーマ

- TencentのLIVoice-Simul-4Bによるストリーミング音声対音声の同時通訳について、構成、対応言語方向、設定、作者評価、取得と利用の条件をまとめた記事。記事は筆者未実測と明記している。

## 著者の主張

- 記事によると、中国語・英語・日本語・韓国語の5言語対10方向に対応し、入力をチャンク単位で処理して訳文と24kHz音声を段階的に生成する。記事が紹介する作者評価では、日本語を含む8方向の最初の音声までの中央値は4.808秒。これは作者による評価値で、記事筆者の実測ではない。

## 裏取り・注意点

- Tencentの公式モデルカードでも10方向、24kHz音声、デフォルト1,920msチャンクと複数の選択肢、write_thresholdの調整、約14GBの統合重み、BF16対応NVIDIA GPU 1枚でのリアルタイム1セッションという説明を確認できる。モデルカードは1,920msが端から端までの遅延ではないと明記し、作者評価について比較システムと遅延計測条件が厳密には同じでないこと、実性能が設定に依存することも説明している。日本語対応は確認できるが、日本語方向だけの評価値を記事本文の要約からは分離できない。重みの取得にはアクセス申請と承認が必要。重みはApache-2.0とされる一方、公式モデルカードはEU内での利用を対象外と説明し、話者の同意なしに声を模倣・クローンする用途を禁じている。記事内ではpickle形式の重みを安全点検する手順にも触れているが、その手順の有効性や実機での再現性はこの記事単体では独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日の確認：[記事ページ](https://make-profit.net/2026/12/16/genai-lab-213-tencent-livoice-simul-4b-dec-15-streaming-speech-to-speech-simultaneous-translation-ja-en-zh-ko-10-directions-source-voice-24khz-qwen3-5-4b-thinker-0-6b-talker-voxtral-cosyvoice3-one-14g/)。技術仕様・利用条件・評価条件の照合：[Tencent公式モデルカード](https://huggingface.co/tencent/LIVoice-Simul-4B)。推論コードの案内とREADME確認：[Tencent公式GitHubリポジトリ](https://github.com/Tencent/LIVoice-Simul)。

## 変更履歴

- 2026-12-26: 初回登録
