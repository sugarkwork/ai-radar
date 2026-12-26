---
name: "ComfyUI + MiniMax H3 + Telaでのキャラクター置換の調整手順"
genre: "video-gen"
url: "https://x.com/fanju_ai/status/2132475699047039041"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "投稿本文に記載された完全なワークフロー、モデル／LoRAの正確な配布元・版、入力素材は確認できていない。各数値は投稿者の設定例であり、再現性や一般的な効果は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fanju_ai/status/2132475699047039041"]
fetched_at: "2026-12-26T15:53:28.177992+00:00"
---

# ComfyUI + MiniMax H3 + Telaでのキャラクター置換の調整手順

## テーマ

- ComfyUI、MiniMax H3 Ref2VA、Telaを使った広角ステージ映像向けのキャラクター置換について、投稿者が報告した調整例。

## 著者の主張

- 投稿者は、RTX 5090でDWPoseとマスクを使わず、全身の広角映像、舞台照明、歌唱リップシンク、小道具を含む例を処理したと述べている。顔の明瞭さには第1段階を0.5〜0.6 MPにし、第2段階のRef2VAにはキャラクター参照画像だけを入れて1080pへアップスケールする方法を挙げる。第2段階ではTurbo 4-step + LCMを避け、Pika v1 + Eulerと弱いリアリズムLoRAを使うこと、手やマイクの細部にはEulerを4〜5ステップ、denoise 0.25〜0.28にすること、口の動きを静止参照に固定しすぎないようキャラクター置換LoRAを約0.65に抑えることを提案している。これらの効果説明と成功報告は投稿者によるもので、独立実測ではない。

## 裏取り・注意点

- MiniMaxの公式リポジトリはRef2VAを参照画像・動画・音声とテキストから音声付き動画を生成するタスクとして説明し、ComfyUIの利用先も案内している。Tela連携ノードの公開READMEにはRef2VAと二段階処理の例がある。ただし、今回の投稿と同じ入力・チェックポイント・LoRA・設定を使った手順や出力は確認できず、投稿の数値が別環境でも有効かは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿本文: [作者の投稿](https://x.com/fanju_ai/status/2132475699047039041)。投稿日の確認には作者投稿を表示するミラーを参照。機能説明: [MiniMax公式H3リポジトリ](https://github.com/MiniMax-AI/MiniMax-H3)。ComfyUI/Telaの例: [ComfyUI-Mie-Tela README](https://github.com/MieMieeeee/ComfyUI-Mie-Tela)。

## 変更履歴

- 2026-12-26: 初回登録
