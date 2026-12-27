---
name: "open-cascadeとGemma-4-31B-Persona-Voiceによる音声会話構成と作者報告"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yide9i/gemma431bpersonavoice_opencascade_opensource/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "投稿時の構成説明ではNVIDIA ParakeetとBreeze TTS 2を挙げているが、確認時点の公式READMEはQwen3-ASRとBreeze TTS 2またはFish Audio Drama 3を記載している。構成が更新されている可能性があるため、投稿の起動手順・依存条件やベンチマーク値が現行版にも当てはまるかは未確認。比較結果は投稿者の報告であり、独立実測ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132099381322989971"]
fetched_at: "2026-12-27T02:20:03.232541+00:00"
---

# open-cascadeとGemma-4-31B-Persona-Voiceによる音声会話構成と作者報告

## テーマ

- open-cascadeを使った音声会話パイプラインの構成、起動方法、モデルや音声サービスの切替方法を紹介する投稿。投稿者はspeech-to-speechと呼んでいるが、説明されている構成は音声認識（STT）→テキスト応答生成（LLM）→音声合成（TTS）の組み合わせ。

## 著者の主張

- 投稿者は、`git clone https://github.com/egotv/open-cascade && cd open-cascade && ./up.sh`で起動でき、`.env`で各要素を切り替えられると説明している。また、31人によるGPT-Liveとの比較でopen-cascade側が17人、GPT-Live側が9人、同程度が5人に選ばれたことや、自然な人らしさの評価が4.00対3.68だったことを報告している。いずれも投稿者の説明・報告であり、独立した測定結果としては確認していない。

## 裏取り・注意点

- 公式GitHub READMEにも起動手順、`.env`による構成切替、ローカル実行と外部サービス利用の説明がある。READMEの現行記載では音声認識にQwen3-ASRを使い、音声合成はBreeze TTS 2またはFish Audio Drama 3としているため、投稿時の構成説明とは一部異なる。投稿の具体的な手順・構成はナレッジとして掲載できるが、現行版での再現性や投稿内の比較結果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿本文：[Reddit投稿](https://www.reddit.com/r/LocalLLaMA/comments/1yide9i/gemma431bpersonavoice_opencascade_opensource/)。現行構成・README：[egotv/open-cascade](https://github.com/egotv/open-cascade)。GGUFモデルの配布・利用例：[Hugging Faceモデルページ](https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF)。

## 変更履歴

- 2026-12-27: 初回登録
