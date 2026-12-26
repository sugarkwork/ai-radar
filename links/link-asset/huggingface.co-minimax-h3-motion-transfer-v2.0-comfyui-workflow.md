---
name: "MiniMax H3 Motion Transfer v2.0 ComfyUI workflow"
genre: "link-asset"
url: "https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/workflows/minimax_h3_motion_transfer_workflow_v2.0.json"
pricing: "free"
pricing_detail: "Hugging Face上でworkflow JSONを公開配布。ダウンロードリンクを掲載。"
signup_required: false
flags: ["unverified"]
risk_notes: "生成品質や入力動画ごとの再現性は独立検証されていない。"
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Alissonerdx/status/2136696213718090081"]
fetched_at: "2026-12-26T08:57:49.650572+00:00"
---

# MiniMax H3 Motion Transfer v2.0 ComfyUI workflow

## 目的

- MiniMax H3向けのComfyUI workflow。参照画像の被写体にガイド動画の動きを反映する用途として作者が配布している。

## 何ができるか

- 配布元ガイドでは人物・生物・物体・乗り物を対象例として説明。複数の参照画像を使い、TARAでガイド動画との時間的な整合を取る構成。workflowにはTARAのreference_mass既定値0.8が記載されている。これらは配布者の説明であり、生成結果の品質を独立に確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象のワークフローJSONについて、配布元は適用ライセンス名や版を明示していない。BFS Motion Transfer Community License 1.0はMotion TransferのLoRA重みファイルとその派生重みに限定され、ワークフローJSONには適用されない。（出典: https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/LICENSE_MOTION_TRANSFER.md）
商用利用: 対象のワークフローJSON自体の商用利用条件は確認できない。READMEにある動画・映画での商用利用可の記載はMotion Transfer LoRAについての説明で、ワークフローJSONへの許諾とは確認できない。（出典: https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/README.md）
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: 対象はMotion Transfer v2.0のComfyUIワークフロー。配布元のファイル一覧で「minimax_h3_motion_transfer_workflow_v2.0.json」として掲載され、ダウンロード表示は264 kB。確認できる形式は.json。（出典: https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/tree/main/workflows）

## 料金

- workflow JSONはHugging Face上で公開ダウンロード可能。推論にはMiniMax H3等の別モデル・環境が必要で、実行コストはこのworkflowの配布料金とは別。

## 登録の要否

- 配布ページに公開ダウンロードリンクあり。ページ上でログイン必須との記載は確認できず。

## 変更履歴

- 2026-12-26: 初回登録
