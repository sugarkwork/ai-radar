---
name: "MiniMax-M3.1-Flash"
genre: "agent-framework"
url: "https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash"
model: "MiniMaxAI/MiniMax-M3.1-Flash"
license: "other"
downloads: 63358
likes: 601
created: "2026-10-17"
updated: "2026-11-05"
flags: ["unverified"]
risk_notes: "投稿者は13モデル中12モデルが動作したと報告していますが、どのモデルが動作したかは投稿文では特定できず、MiniMax-M3.1-Flashの動作可否は不明です。必要VRAMや投稿環境での性能も確認できていません。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:10:13.121901+00:00"
---

# MiniMax-M3.1-Flash

## 出来ること

- MiniMax公式モデルカードでは、テキスト・画像・動画を入力し、テキストを出力するマルチモーダルMoEモデルと説明されています。コーディング、エージェント型ワークフロー、コンピューター操作、サイバーセキュリティ用途を挙げています。総パラメーター数は約428B、トークンあたりの活性化パラメーターは23B、コンテキスト長は最大100万トークンと記載されています。

## 目的・背景

- 公式カードによると、M3.1-FlashはM3のMoE構成を引き継ぎ、全層のスパースアテンション、量子化を考慮した学習、DSpark投機的デコードを採用しています。これらが効率を改善するという説明は提供元の主張です。利用可能なコンテキスト長や処理速度はGPUメモリとサービング設定に依存します。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリにモデルファイルとチャットテンプレートがあります。モデルカード上ではSafetensors、F32・BF16・F8_E4M3・U8のテンソル形式が表示されています。

## 実行条件

- 公式カードはローカルサービング用としてSGLang、vLLM、TokenSpeedを推奨し、Transformersなどの追加統合は進行中としています。vLLMの例は`pip install vllm`後に`vllm serve "MiniMaxAI/MiniMax-M3.1-Flash"`で起動します。GPUメモリや構成によって利用可能なコンテキスト長・スループットが変わります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face CLIで`hf download MiniMaxAI/MiniMax-M3.1-Flash --local-dir MiniMax-M3.1-Flash`として取得し、対応する推論フレームワークでサーブします。公式推奨サンプリング設定はtemperature=1.0、top_p=0.95です。推論時のreasoning_effortはチャットテンプレートでlow、medium、high、xhigh、maxから設定します。

## 変更履歴

- 2026-12-27: 初回登録
