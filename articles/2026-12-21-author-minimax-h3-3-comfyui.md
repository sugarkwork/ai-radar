---
name: "MiniMax H3の生成時間を縮める3方式の比較とComfyUI設定"
genre: "video-gen"
url: "https://vfx-desk.com/articles/yt-oes1elpmcqm"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "時間・メモリ・画質・台詞の結果は動画投稿者の環境での報告で、独立実測ではない。画質評価は投稿者1人による。記事は10プロンプト×2シードとしつつ22行の内訳を示しており、差分の説明がない。UltraFrameの潜在アップスケーラーの個別ライセンスは記事で特定できていない。記事記載の生成物利用条件はMiniMax H3のライセンスに依存する。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136343007934939644"]
fetched_at: "2026-12-25T12:15:42.019505+00:00"
---

# MiniMax H3の生成時間を縮める3方式の比較とComfyUI設定

## テーマ

- MiniMax H3の動画生成を3〜4ステップに減らすAnyFlow 2.0、UltraFrame、PDMDについて、RTX 5090上の処理時間・メモリ使用量・投稿者による画質選択・台詞の一致を比べ、ComfyUIの設定と運用上の注意をまとめた記事。

## 著者の主張

- 記事によると、5秒の音声付きクリップの保存までの時間は、RTX 5090（32GB）でPDMDが55秒、AnyFlow 2.0が60秒、UltraFrameが1920×1088で76秒、標準H3の20ステップが3分50秒。方式名を伏せた選択は22行中AnyFlow 10、PDMD 8、UltraFrame 3、引き分け1で、台詞10件の照合ではPDMDとUltraFrameが全件一致、AnyFlowは9件一致だったと報告している。AnyFlowはRef2VA用LoRAを強度1、4ステップで実行し、UltraFrameはアダプター、潜在アップスケーラー、ComfyUIノードを使う手順を紹介。2Kを時間方向に分割すると処理が短縮する一方で継ぎ目に映像の飛びが出たこと、方式切替時にComfyUI再起動が必要になったことも著者が記述している。これらの性能・品質値や挙動は投稿者の説明であり、記事側の独立実測ではない。

## 裏取り・注意点

- 記事は動画の概要欄、自動字幕、画面を根拠としており、記事側では生成・計測をしていないと明記。評価者は投稿者1人で、10プロンプト×2シードという説明に対して22行になった理由も確認できていない。UltraFrameの潜在アップスケーラーの個別ライセンスは特定されていない。記事にはAnyFlow 2.0とPDMDのLoRAをApache 2.0、UltraFrameのアダプターとノードをAGPL-3.0と記載し、生成物の利用にはMiniMax H3のライセンス条件が適用されるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日・方式の比較・設定・注意点）：https://vfx-desk.com/articles/yt-oes1elpmcqm
比較対象の動画：https://www.youtube.com/watch?v=OEs1ElpmcQM

## 変更履歴

- 2026-12-25: 初回登録
