---
name: "Minimax-h3_Singularity"
genre: "video-gen"
url: "https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity"
model: "WarmBloodAban/Minimax-h3_Singularity"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルページのライセンス表示はApache-2.0ですが、基盤のMiniMax H3公式資料はCommunity License Agreementを示しています。派生モデルへの適用条件や地域・商用利用条件はこの配布ページだけでは確定できないため、利用前に両方の条件を確認してください。V3の更新先は別リポジトリへ移ったと配布者が案内しています。"
downloads: 1018743
likes: 1005
created: "2026-09-05"
updated: "2026-12-19"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2136371228302770530"]
fetched_at: "2026-12-25T20:19:18Z"
---

# Minimax-h3_Singularity

## 出来ること

- 作者のモデルカードによると、ComfyUIでText-to-Video、Image-to-Video、Reference-to-Video、Video-to-Videoに対応するMiniMax-H3派生モデルです。作者はV2について、プロンプト追従や動作の幅、画風表現の改善を説明しています。これらの品質・効果は作者の説明であり、独立した実測ではありません。

## 目的・背景

- 作者は、MiniMax-H3のチェックポイントを融合して追加調整し、動画生成での動き、画質、プロンプト制御を改善する目的のモデルとして説明しています。

## 収録ファイル

- モデルリポジトリには、INT8やBF16を含む複数の`.safetensors`重みと、プロンプト作成仕様のMarkdownファイルが掲載されています。ファイル一覧にはV2のBF16重み（約66.3 GB）とINT8重み（約34 GB）も確認できます。

## 実行条件

- モデルカードはComfyUIでの利用を案内しています。掲載重みは大容量ですが、必要VRAM、対応ComfyUI版、依存ノードなどの具体的な実行条件は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者は、被写体・動作・環境・カメラの動き・画風を明確に書き、矛盾や反復を避けるよう推奨しています。V2ではプロンプトをおよそ5,000文字以内にする目安も記載されています。

## 変更履歴

- 2026-12-25: 初回登録
