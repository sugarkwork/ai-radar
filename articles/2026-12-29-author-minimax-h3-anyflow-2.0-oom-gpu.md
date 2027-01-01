---
name: "MiniMax H3 + AnyFlow 2.0で初回OOM後の再実行を観察したGPUメモリ記録"
genre: "article"
url: "https://make-profit.net/2026/12/29/genai-lab-285-minimax-h3-anyflow-2-0-first-run-oom-65s-rerun-3-of-3-gpu-vram-log-rtx-5060-ti-dec-2026/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "GPU 0にテキストエンコーダーのメモリが残った状態で動画モデルが読み込まれたことが停止原因という説明、および同設定での再実行が有効という助言は著者の観察・解釈であり、他環境での再現性は未確認。ComfyUI公式資料はMiniMax H3の設定やワークフローを説明しているが、この記事の特定環境での測定結果を独立検証していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Phantom_202601/status/2137842645007479128"]
fetched_at: "2027-01-01T01:42:32.317080+00:00"
---

# MiniMax H3 + AnyFlow 2.0で初回OOM後の再実行を観察したGPUメモリ記録

## テーマ

- ComfyUIでMiniMax H3とAnyFlow 2.0を使った動画生成中に起きた初回のメモリ不足停止と、その後の連続完走について、GPUおよびPCメモリの記録を紹介する記事。

## 著者の主張

- 著者はRTX 5060 Ti 16GBを2枚搭載した環境で、15秒・0.8MPの生成を4回実行し、1回目は65秒で停止、設定を変えなかった2〜4回目は完走したと報告。初回はテキストエンコーダーがGPU 0に載り、動画モデル読み込み後にGPU 0が15.55GiBに達した一方、後続実行ではテキストエンコーダーがGPU 1に載ったと説明している。完走時の所要時間は17分26秒、18分16秒、17分35秒。著者は初回に停止した場合、設定を下げる前に同条件で再実行することを提案している。これらは記事著者による観察・解釈として記載する。

## 裏取り・注意点

- ComfyUI公式ドキュメントはMiniMax H3のComfyUIワークフロー、チェックポイント、解像度・長さ・ステップ設定を案内している。ただし、記事のGPU配置と再実行結果を検証した資料ではない。記事の測定結果や、再実行で停止を回避できるという助言を他環境へ一般化できるかは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日：[make-profit.net](https://make-profit.net/2026/12/29/genai-lab-285-minimax-h3-anyflow-2-0-first-run-oom-65s-rerun-3-of-3-gpu-vram-log-rtx-5060-ti-dec-2026/)。関連する公式手順・仕様：[ComfyUI公式 MiniMax H3 in ComfyUI](https://github.com/Comfy-Org/docs/blob/main/tutorials/video/minimax/minimax-h3.mdx)。

## 変更履歴

- 2027-01-01: 初回登録
