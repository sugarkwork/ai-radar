---
name: "Agent-Venus-35BA3B"
genre: "agent-framework"
url: "https://huggingface.co/inclusionAI/Agent-Venus-35BA3B"
model: "inclusionAI/Agent-Venus-35BA3B"
license: "apache-2.0"
downloads: 5713
likes: 206
created: "2026-12-22"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "投稿者報告の52.66秒・65.56秒は各モデル1回の比較で、モデルカード上の独立した再現確認はない。モデルカードの実行例は単一GPU・BF16・256Kコンテキストを示すが、必要なGPUメモリ量は掲載ページで特定できない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137159727448572293"]
fetched_at: "2026-12-28T07:14:42.221748+00:00"
---

# Agent-Venus-35BA3B

## 出来ること

- inclusionAIはAgent-Venus-35BA3Bを、ツール、ファイル、ブラウザー、デスクトップアプリを扱うマルチモーダルMoEエージェントとして説明している。モデルカードにはベンチマーク表とデスクトップ操作用CUA Skillの案内がある。投稿者はMac上のエージェント環境で、ツール操作を含む9ターンの課題を実行し、Agent-VenusとQwen4の両方が合格したと報告している。時間の比較は投稿者による各1回の実験であり、一般化できる性能値としては確認されていない。

## 目的・背景

- ツール利用やコンピューター操作を含むエージェント作業を対象とするモデル。投稿者は回答速度だけでなく、ツール呼び出しを含めて課題を終えるまでの時間を比べる目的で実験したと紹介している。

## 収録ファイル

- Hugging Faceの配布ページにBF16のSafetensors重みが掲載されている。モデルカード表示のモデルサイズは57B parameters。ライセンス表示はApache-2.0。

## 実行条件

- モデルカードのQuick StartはvLLM、単一GPU、BF16重み、256Kコンテキストでのサービング例を示し、GPU並列数とコンテキスト長はハードウェアに合わせて調整するよう案内している。起動例は`--trust-remote-code`を使うため、カードは有効化前にリポジトリ内Pythonコードを確認するよう注意している。CUA利用では専用ツール定義を各リクエストに渡し、指定のvLLM parserを維持するよう説明されている。必要なGPUメモリ量はページの例だけでは確定できない。

対応言語: モデルカードのメタデータにはEnglishとChineseが登録されている。これはメタデータ上の言語表示であり、全タスクでの対応範囲を示すとは限らない。（出典: https://huggingface.co/inclusionAI/Agent-Venus-35BA3B）
日本語対応: 日本語対応の明示的な説明は確認できず、不明。（出典: https://huggingface.co/inclusionAI/Agent-Venus-35BA3B）

## 使い方

- モデルカードの例では`vllm serve inclusionAI/Agent-Venus-35BA3B --host 127.0.0.1 --port 8000 --trust-remote-code --tensor-parallel-size 1 --max-model-len 262144 --enable-prefix-caching --enable-auto-tool-choice --tool-call-parser qwen4 --reasoning-parser qwen4`でサーバーを起動する。OpenAI互換クライアントのbase URLは`http://127.0.0.1:8000/v1`。推奨サンプリング設定はtemperature=1.0、top_p=0.95、top_k=20。reasoning_effortの既定はxhighで、短い推論にする例としてlowが案内されている。

## 変更履歴

- 2026-12-28: 初回登録
