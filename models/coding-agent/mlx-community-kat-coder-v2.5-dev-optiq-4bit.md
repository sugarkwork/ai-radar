---
name: "KAT-Coder-V2.5-Dev-OptiQ-4bit"
genre: "coding-agent"
url: "https://huggingface.co/mlx-community/KAT-Coder-V2.5-Dev-OptiQ-4bit"
model: "mlx-community/KAT-Coder-V2.5-Dev-OptiQ-4bit"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿はこのモデルを個人制作スタジオ向けとして紹介しているが、配布元READMEはcoding modelと記載しており、投稿記載の推奨構成（64GBメモリMac / 24～32GB VRAM PC）をこの配布物で確認できる根拠はREADMEにない。対象はMLX量子化版で、READMEはApple Silicon向けと説明。実行可能な環境・必要メモリは利用環境により確認が必要。"
downloads: 44353
likes: 24
created: "2026-07-24"
updated: "2026-11-28"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:36:45.963806+00:00"
---

# KAT-Coder-V2.5-Dev-OptiQ-4bit

## 出来ること

- 配布元は本モデルをKAT-Coder-V2.5-DevのMLX混合精度量子化版で、コーディング向けモデルと説明している。optiq serveでローカルサーバーを起動し、OpenAI互換エンドポイント、OptiQ Lab、またはoptiq codeから利用できる。モデルカードは推論型コーダーとも説明するが、性能や実用性は独立検証されていない。

## 目的・背景

- mlx-communityが配布する、KAT-Coder-V2.5-Devを基にしたOptiQ混合4/8-bit MLX量子化モデル。配布元READMEによると、400個のprojectionを4-bit、111個を8-bitに割り当てたstatic構成で、約4.51 bits/weight、ディスク上のサイズは約20 GB。Hugging Faceページの表示サイズは21.9 GB。

## 収録ファイル

- Safetensors形式のモデル配布物。モデルページには35B parameters、MLX、4-bitと表示されている。

## 実行条件

- READMEはApple Silicon向けMLXモデルとして説明している。optiqを使う場合は `pip install -U optiq` の後、`optiq serve --model mlx-community/KAT-Coder-V2.5-Dev-OptiQ-4bit` で起動する手順。READMEはstock mlx-lmでもqwen3_5_moeを読み込めるとし、optiq serveでは混合精度ロード、KV-cache量子化、OptiQ Labを追加すると説明。実機での動作や必要メモリ量は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元READMEの例では、optiq serveで起動後 `http://localhost:8000/v1` を利用する。Hugging Faceページにはmlx-lmの `load()` と `generate()` を使うPython例、および `mlx_lm.chat --model "mlx-community/KAT-Coder-V2.5-Dev-OptiQ-4bit"` で対話を始める例も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
