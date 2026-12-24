---
name: "ACE Music v1 Flashの音声コードをYuE2でレンダリングする手順"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yms9uo/you_can_render_ace_music_v1_flash_audio_codes/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "音質が大幅に向上するという比較評価は投稿者の報告で、独立した実測ではない。投稿者自身が例示ワークフローを初心者向けではなく、開発中ノードを使うため動作保証がないと記載。公式PRのレビューには、長い入力でのGPUメモリ不足やスケジュール付きconditioningの扱いに関する指摘があるため、実用性・再現性と長尺入力時の挙動は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aiaicreate/status/2133725181151703550"]
fetched_at: "2026-12-24T20:10:29.208324+00:00"
---

# ACE Music v1 Flashの音声コードをYuE2でレンダリングする手順

## テーマ

- ACE Music v1 Flashで生成した音声コードをYuE2のDiTでレンダリングするComfyUIの手順。投稿者は、ACE Flashで作ったコードや構成を保ちながらYuE2で音声化する方法として説明している。

## 著者の主張

- 投稿者は、ACE Flashの音声コードをYuE2へ渡すと音質が大きく改善し、生成スタイルや発音も保たれると報告。例として、ACE Flashでコードを生成し、YuE2でレンダリングする比較音源を掲載している。これらは投稿者による評価・作例であり、独立評価ではない。

## 裏取り・注意点

- 投稿本文は、ワークフロー断片と当初必要だったカスタムノードのPRを案内している。ComfyUI公式PR #18535では、ACE Musicの音声コードをYuE2へ渡す`YuE2EncodeAceMusicFlashAudioCodes`ノードが追加され、2026-12-17にmasterへマージされたことを確認。公式PRの説明も高音質化を目的としているが、音質改善の独立した比較測定を示すものではない。PRレビューには長いコード列とプロンプトによるメモリ不足、およびスケジュール付きconditioningで先頭の入力だけが使われる可能性の指摘がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://www.reddit.com/r/StableDiffusion/comments/1yms9uo/you_can_render_ace_music_v1_flash_audio_codes/
公式実装PR: https://github.com/Comfy-Org/ComfyUI/pull/18535
投稿者のワークフロー断片: https://gist.github.com/blepping/8605992c96f0543e70b9a92cfc859446

## 変更履歴

- 2026-12-24: 初回登録
