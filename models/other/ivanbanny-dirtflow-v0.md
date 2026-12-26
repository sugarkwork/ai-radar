---
name: "Dirtflow v0"
genre: "other"
url: "https://huggingface.co/IvanBanny/dirtflow-v0"
model: "IvanBanny/dirtflow-v0"
license: "apache-2.0"
downloads: 0
likes: 3
created: "2026-11-06"
updated: "2026-11-06"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133132530224112121"]
fetched_at: "2026-12-26T02:58:24Z"
---

# Dirtflow v0

## 出来ること

- テキスト、観測済みブロック、編集範囲、読み取り専用の周辺コンテキストを条件に、Minecraftの建築を生成・編集する2段階モデル。形状を生成した後、候補位置に完全なブロック状態を割り当てる。build/replace、complete、repair、materialsの各タスクに対応するとモデルカードに記載されている。Minecraft外の選択範囲はエンジンが元のブロックに戻すため編集境界は固定されるが、周辺にどれだけ適合するかはモデルの品質に依存する。

## 目的・背景

- TRELLIS 1.0由来のテキスト条件付き3DフローをMinecraftのブロック状態生成・編集向けに適応したモデル。形状段階とブロック状態段階を分け、選択範囲と周辺の既存ブロックを条件に利用する。作者は建築実験・Minecraft生成編集の研究向けとしている。開発比較は小規模で非ブラインドのAIエージェントによる目視評価であり、広いプレイヤー層での性能や好みは未測定。細部や複雑な指示、安定した建築機能の保証には限界がある。

## 収録ファイル

- モデルカードによると約9.3 GBのバンドルに、形状段階の重みと構造codec（stage1.pt、4.47 GB）、ブロック状態段階の重み（stage2.pt、4.32 GB）、CLIPテキスト重み（約0.49 GB）および関連アセットを収録。エンジンとMinecraft modは別のリンク先。

## 実行条件

- 作者の参照環境はPython 3.12、PyTorch 2.12.0、CUDA 13.2、Transformers 5.13.0。GPU実行にはBF16対応のNVIDIA GPUと互換ドライバーが必要。CPUでのロードは可能だが、対話的な生成速度は未確認。必要VRAMは選択領域とコンテキストに依存し、キャンバスに収まる領域でもVRAM不足となる場合がある。Minecraftの出力語彙は1.21.11の完全なブロック状態。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順では、先に作者のengine READMEに従ってエンジン環境を用意し、`dirtflow-engine`を実行する。初回に約9.3 GBのモデルバンドルを取得し、準備後はMinecraft modから選択範囲とプロンプトを送る。GPUなしでの取得・ハッシュ検証には`dirtflow-engine --download-only`を使える。別ディレクトリに置く場合は`hf download IvanBanny/dirtflow-v0 --revision v0.1.0 --local-dir ./dirtflow-v0`の後、`dirtflow-engine --model ./dirtflow-v0`を実行する。推奨開始設定は各段30 Euler steps、guidance scale 5、候補1件。これらは作者の文書に記載された手順であり、ここでは実機動作を独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
