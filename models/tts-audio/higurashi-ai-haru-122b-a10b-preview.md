---
name: "Haru-122B-A10B-Preview"
genre: "tts-audio"
url: "https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview"
model: "higurashi-ai/Haru-122B-A10B-Preview"
license: "apache-2.0"
downloads: 1306
likes: 497
created: "2026-11-25"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "研究用プレビュー。作者は事実情報源として信頼できず、アシスタントのような指示追従をしないこと、会話によって無応答になることがあると記載。キャラクターカードや参照音声で挙動が変わる。実機での速度・品質・再現性は独立確認していない。参照音声は利用権のあるものに限る。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:24:33Z"
---

# Haru-122B-A10B-Preview

## 出来ること

- 作者の説明では、音声を聞きながら音声とテキストを同時に出力する全二重の音声対話モデル。約133ミリ秒ごとのフレームで入力音声を処理し、応答音声とテキストを生成する。公式READMEは英語、スペイン語、ポルトガル語、ドイツ語、フランス語、中国語、日本語、ロシア語、韓国語を挙げている。これは作者の説明であり、独立した品質評価ではない。

## 目的・背景

- Qwen3.5-122B-A10Bを基盤に、音声関連部品を加えて音声対話で継続事前学習し、安定性向けに合成全二重対話300時間と実際の2チャンネル会話録音で追加学習したと作者は説明している。研究用プレビューとして公開。

## 収録ファイル

- モデルカードにはBF16重み（複数のsafetensors shard）、設定、tokenizer、Apache License 2.0が記載されている。音声codecのパラメータにはMITライセンスのVibeVoice acoustic tokenizer由来のものを含むと説明されている。

## 実行条件

- モデルカード記載のvLLM-Omniとharu_vllmを使う構成では、合計約250 GBのGPUメモリが目安。作者の同梱設定例は80 GB以上のGPU 4基。READMEにはNVFP4版のBlackwell GPU向け構成と、GGUF版をllama.cppで動かす構成も記載されている。BF16モデルカードの例では単一GPUに収まる場合の設定変更も説明されている。参照音声は同梱されず、利用者が用意する必要がある。

対応言語: 公式Haru READMEは英語、スペイン語、ポルトガル語、ドイツ語、フランス語、中国語、日本語、ロシア語、韓国語を記載。（出典: https://github.com/higurashi-ai/Haru）
日本語対応: 公式Haru READMEの対応言語一覧に日本語を含む。（出典: https://github.com/higurashi-ai/Haru）

## 使い方

- モデルカード記載のvLLM-Omni手順：`git clone https://github.com/higurashi-ai/Haru && cd Haru`、`pip install vllm==0.32.0 vllm-omni==0.32.0 && pip install -e ./haru -e ./haru_vllm`、`vllm serve higurashi-ai/Haru-122B-A10B-Preview --omni --deploy-config "$(python -m haru_vllm.deploy haru_122b)"`。続けて`python -m haru.server --backend vllm --vllm-url http://localhost:8000`でWebデモを起動する。これは作者の公開手順であり、独立した実行確認ではない。

## 変更履歴

- 2026-12-15: 初回登録
