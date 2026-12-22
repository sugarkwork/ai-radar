---
name: "MiniMax H3とComfyUI Video BuilderによるMV制作手順"
genre: "video-gen"
url: "https://www.reddit.com/r/StableDiffusion/comments/1ypkeon/minimaxh3_impressed_again_made_in_comfyui_with_my/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "X投稿にあるRTX 3080 Ti・RAM 32GBでのGGUF構成と約10時間の本生成は、元記事では確認できない。必要条件や所要時間としては採用しない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134878261532393893"]
fetched_at: "2026-12-21T11:45:54.282084+00:00"
---

# MiniMax H3とComfyUI Video BuilderによるMV制作手順

## テーマ

- ComfyUIでキャラクター参照と開始フレームを用意し、各シーンを2ステップで試作。採用した構図を基に20ステップで再生成し、潜在空間で拡大するMV制作手順。

## 著者の主張

- 作者はH3 Imageでキャラクターシートと開始フレームを作成。Euler/beta、8ステップ、CFG 1、Enhancer LoRA 1.0、Seedreamstyle LoRA 0.3を使用した。動画の試作は1280×704、PiH3 2-step LoRA 1.0、res_multistep/simple。採用後は同じプロンプト、シード、開始フレーム、参照シートで新規に本生成し、20ステップ、Self-Refining Sampler+、LoRAなしを使用。第2パスはTurbo LoRA 1.0、4ステップ、denoise 0.30、潜在アップスケール1.5倍。音楽はYuE2で制作し、任意でSunoのカバーをaudio influence 75%に設定。Claudeと場面ごとにプロンプトを調整したという。

## 裏取り・注意点

- 元記事では試作映像は最終映像に流用しないと明記。作者は10秒の試作が3分未満、全体は約1日半と報告している。性能は独立実測されていない。公式READMEはMiniMax H3のシーン制作と組み立てを説明する。現行READMEではソース利用条件に商用制限があり、映像の商用利用とソフトウェア自体の商用提供を区別している。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者の制作記録](https://www.reddit.com/r/StableDiffusion/comments/1ypkeon/minimaxh3_impressed_again_made_in_comfyui_with_my/)・[作者のセットアップ記事](https://www.reddit.com/r/StableDiffusion/comments/1xr1o0p/getting_started_fully_local_oneshot_music_videos/)・[公式README](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl#readme)・[2パスのワークフロー](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl/blob/main/Workflows/MiniMax-H3-Two-Stage-Sampling-v2/workflows/VRGDG_MiniMaxH3_2Pass_MusicVideo_Shareable.json)

## 変更履歴

- 2026-12-22: 初回登録
