---
name: "LightX2V MiniMax-H3 Turbo LoRA"
genre: "video-gen"
url: "https://huggingface.co/lightx2v/Minimax-h3-Turbo"
model: "lightx2v/Minimax-h3-Turbo"
license: "other"
downloads: 2260592
likes: 1226
created: "2026-08-07"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "投稿にある4ステップv1.3の追加とComfyUI版1.96GB・v1.0との差し替え可否は、今回確認した配布元の一次資料では確認できなかった。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/sep_is_heim/status/2125341689615442101"]
fetched_at: "2026-12-28T06:37:47.146233+00:00"
---

# LightX2V MiniMax-H3 Turbo LoRA

## 出来ること

- MiniMax-H3向けの動画生成用Turbo LoRA。配布元モデルカードは、8ステップのv1.2を29ステップのベースモデルなどと並べた比較例を示し、選定した例ではv1.2のプロンプト追従と視覚的明瞭さがv1.1やPika LoRAより良く、ベースモデルに近いと説明している。これは配布者による比較説明であり、一般的な品質保証や独立評価ではない。

## 目的・背景

- 配布元はMiniMax-H3での推論ステップ削減を目的とする蒸留LoRAとして案内。LightX2V READMEは、8ステップ版で768p動画と同期音声を生成できると説明している。

## 収録ファイル

- Hugging Faceのモデルカードでライセンスは minimax-h3-community-license-agreement と表示。配布ページには複数のAdapterが含まれる。投稿にあるComfyUI版1.96GBというサイズは一次資料で確認できなかった。

## 実行条件

- 配布元のLightX2V MiniMax-H3 READMEには、8ステップv1.2を使う設定例として768p、Euler 8ステップ、video/audio shift 12/3、strength 1が記載されている。ベースのMiniMax-H3およびLightX2Vの実行環境が必要。ComfyUIでの具体的な導入・差し替え手順は今回確認した資料から特定できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- LightX2VのMiniMax-H3推論ガイドを参照し、ベースモデルと対象タスクに合ったLoRAファイルを選び、設定例のステップ数・scheduler・shiftを合わせて使う。ガイドはAdaLN cacheの準備や設定JSONの指定も案内している。ComfyUIでv1.0と差し替える手順は未確認。

## 変更履歴

- 2026-12-28: 初回登録
