---
name: "MiniMax H3のComfyUI H3-08ワークフロー：ネイティブ1080p・10秒動画の構成と導入手順"
genre: "video-gen"
url: "https://make-profit.net/2026/11/16/genai-lab-97-minimax-h3-native-1080p-10s-dialogue-workflow-rtx-4080-super-16gb-192s-vram-9gb-int8-pruned-3-step-lora-sparse-attention-comfyui-0-45-github-manifest/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "記事の導入手順・性能値・生成結果は記事著者による記述で、今回の独立した動作確認はない。日本語台詞の品質、他GPUでの動作、Linux・Macでの導入も記事では確認されていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2122321619947553080"]
fetched_at: "2026-12-22T00:08:26.911854+00:00"
---

# MiniMax H3のComfyUI H3-08ワークフロー：ネイティブ1080p・10秒動画の構成と導入手順

## テーマ

- MiniMax H3をComfyUIで使い、INT8 ConvRot pruned版DiT、TaoMate FL2VA 3-step LoRA、INT8スパース注意を組み合わせるH3-08／H3-08Bワークフローの記事。

## 著者の主張

- 記事著者は、RTX 4080 SUPER 16GiB上で1920×1080・24fps・240フレームの音声付き動画を192.30〜203.21秒で生成したと報告。GPU全体のピークは8.32〜9.12GiBと記載している。これは著者の報告値で、独立実測ではない。記事はComfyUI v0.45.0 Windows portableへの導入、付属install_h3.pyによるワークフローとノードの配置、--download-modelsによる重み6本の取得、起動フラグ、主な設定を説明している。

## 裏取り・注意点

- 掲載対象は記事そのもの。記事には具体的な導入・設定手順と、作者の実測として区別された結果がある。記事著者自身も未検証点を記し、試験条件はWindows x64、RTX 4080 SUPER 16GiBなどに限られるとしている。日本語台詞の品質、他GPU、Linux・Macでの動作は記事中で確認されていない。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（2026-11-16公開）。本文が挙げる配布元は xuanchiai/comfyui-h3-08-workflows および各Hugging Faceリポジトリ。記事記載の性能値やワークフロー内容は著者の記述として扱う。

## 変更履歴

- 2026-12-22: 初回登録
