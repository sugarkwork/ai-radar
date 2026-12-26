---
name: "Kimi K3.1 Pro"
genre: "other"
url: "https://huggingface.co/moonshotai/Kimi-K3.1-Pro"
model: "moonshotai/Kimi-K3.1-Pro"
license: "other"
downloads: 179732
likes: 2660
created: "2026-11-02"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "投稿の「最低8枚のB300または4台の8x H100が必要」というGPU要件は、確認した公式資料では裏付けられない。公式APIは96個のSafetensors分割と総ファイルサイズ1,561,352,937,446 bytesを示しており、投稿の「1.56TB・96分割」は確認できる。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/LJL06019/status/2124363135507435914"]
fetched_at: "2026-12-26T19:21:49Z"
---

# Kimi K3.1 Pro

## 出来ること

- Moonshot AIは、テキストと画像を扱うオープンウェイトのエージェント型モデルとして公開しています。公式カード記載のコンテキスト長は1,048,576 tokenです。vLLM、SGLangなどでのサービング例と画像入力を含むAPIリクエスト例があります。

## 目的・背景

- Moonshot AIはKimi K3を基にしたK3.1シリーズのモデルと説明し、コーディング、3D制作、金融調査などの能力向上を掲げています。これらは提供者の説明および掲載ベンチマークであり、個別の用途での効果を独立に確認したものではありません。

## 収録ファイル

- 公式モデルリポジトリにはモデルファイル、設定、モデルカード、LICENSEがあります。公式APIはSafetensorsの96分割と総ファイルサイズ1,561,352,937,446 bytesを示しています。モデルカードは総パラメータ2.8Tと表示しています。

## 実行条件

- 公式カードはvLLM、SGLang、TokenSpeedを推奨推論エンジンとして挙げ、Transformers、vLLM、SGLangの利用例を掲載しています。Transformersの例では `trust_remote_code=True` を使用します。必要GPU構成、対応OS、厳密なソフトウェアバージョンは公式カードに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、vLLMの場合 `vllm serve "moonshotai/Kimi-K3.1-Pro"`、SGLangの場合 `python3 -m sglang.launch_server --model-path "moonshotai/Kimi-K3.1-Pro"` でサーバーを起動し、OpenAI互換のChat Completions APIへリクエストします。複数ターンやツール呼び出しでは、返却されたassistantメッセージを `reasoning_content` と `tool_calls` を含めてそのまま次の `messages` に渡すよう公式カードが案内しています。

## 変更履歴

- 2026-12-26: 初回登録
