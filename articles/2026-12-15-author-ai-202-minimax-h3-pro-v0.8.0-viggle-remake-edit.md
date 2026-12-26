---
name: "生成AI研究室(202) MiniMax H3 Pro v0.8.0——長尺動画のViggle Remake・窓分割処理とeditモード"
genre: "article"
url: "https://make-profit.net/2026/12/15/genai-lab-202-minimax-h3-pro-v0-8-0-dec-14-viggle-remake-long-shots-remake-chunked-sampler-latent-hold-124-frame-windows-39-overlap-on-16gb-remake-prompt-claude-or-local-vlm-edit-mode-example-11-no-vi/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "記事著者は自身の環境で未実測と明記。16GBでの124フレーム窓、処理結果、画質・効果は記事内で整理されたREADME・作者の説明に基づき、独立検証は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132581734483169318"]
fetched_at: "2026-12-26T13:44:47.576010+00:00"
---

# 生成AI研究室(202) MiniMax H3 Pro v0.8.0——長尺動画のViggle Remake・窓分割処理とeditモード

## テーマ

- ComfyUI向けMiniMax H3 Pro v0.8.0で追加されたViggle Remakeベースの長尺ショット再編集。窓分割サンプラー、窓ごとのプロンプト生成、人物と動きを保って背景や季節を変えるeditモードを扱う。

## 著者の主張

- 記事によると、Remake Chunked Samplerは動画を重なりのある窓に分割し、前窓の潜在情報を引き継いで処理する。16GB環境の設定例はshort_edge 480で124フレーム窓、例07では294フレームを39フレーム重ねて3窓で処理。Remake Promptは1行の指示と各窓の画像・時刻付きコンタクトシート等をClaudeまたはローカル視覚LLMに渡して窓単位の6節プロンプトを作る。例11はH3-Imageでフレーム84を描き直し、edit用プロンプトを作成して、edit LoRAと6-stepスケジュールで3窓を処理する手順。これらの仕様・数値・効果は記事が作者README等の記述として紹介している。

## 裏取り・注意点

- 記事の公開日はページに2026年12月15日と表示。著者は自身の環境で未実測と記載し、16GBでの窓サイズや結果の再現性は独立確認されていない。記事では、Remakeは元ショットから動きを写すため静止物の編集向きで、降る雪など自ら動くものは薄く出ると作者の注記を紹介している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [生成AI研究室(202) MiniMax H3 Pro v0.8.0](https://make-profit.net/2026/12/15/genai-lab-202-minimax-h3-pro-v0-8-0-dec-14-viggle-remake-long-shots-remake-chunked-sampler-latent-hold-124-frame-windows-39-overlap-on-16gb-remake-prompt-claude-or-local-vlm-edit-mode-example-11-no-vi/)

## 変更履歴

- 2026-12-26: 初回登録
