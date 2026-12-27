---
name: "生成AI研究室(186) tela v0.5.20——RTX 20番台対応、ControlNet-Union v2、潜在2段拡大と第三者ベンチマーク"
genre: "video-gen"
url: "https://make-profit.net/2026/12/13/genai-lab-186-tela-v0-5-20-dec-12-turing-sm75-rtx-20xx-backend-controlnet-union-v2-depth-pose-canny-16gb-streaming-fix-3d-conv-latent-upscaler-selflift-dial-steering-relayvsr-x4-third-party-rtx-3090-4/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "記事執筆者は当方未検証と記載。RTX 3090のベンチマーク値は記事が第三者リポジトリの測定として紹介したもの。記事記載の条件・数値を独立に再測定したものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131915174676476207"]
fetched_at: "2026-12-27T06:30:52.933557+00:00"
---

# 生成AI研究室(186) tela v0.5.20——RTX 20番台対応、ControlNet-Union v2、潜在2段拡大と第三者ベンチマーク

## テーマ

- tela v0.5.20の機能追加と修正、およびRTX 3090環境での第三者ベンチマークをまとめた解説記事。RTX 20番台向けCUDAバックエンド、ControlNet-Union v2、潜在アップスケーラ、操縦ベクトル(--dial)、RelayVSR x4を扱う。

## 著者の主張

- 記事は、ControlNet-Union v2のDepth・Pose・Canny対応、16GB設定でのVRAMピーク12.65GiB、潜在のまま2段階で拡大する機能などを紹介。第三者測定として、RTX 3090でSpark+TeaCache有効時のtela 40.11秒、ComfyUI 233.89秒、telaの6GB VRAM予算で52.21秒・ピーク5.43GiBと記載する。記事自身も、Spark+TeaCacheと素のComfyUIの比較は条件が異なり、密な計算同士では72.62秒対233.89秒と説明している。

## 裏取り・注意点

- 公式v0.5.20リリースでTuring(sm_75) CUDA対応、ControlNet-Union v2、Native 3D-Conv Latent Upscaler、--dial、RelayVSR x4を確認。公式READMEにもControlNetの設定例とVRAM条件の記載がある。記事にあるRTX 3090の実測値は第三者測定としての紹介であり、記事執筆者は未検証と明記。ベンチマーク値は記事記載の測定条件に基づく報告として読む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [対象記事](https://make-profit.net/2026/12/13/genai-lab-186-tela-v0-5-20-dec-12-turing-sm75-rtx-20xx-backend-controlnet-union-v2-depth-pose-canny-16gb-streaming-fix-3d-conv-latent-upscaler-selflift-dial-steering-relayvsr-x4-third-party-rtx-3090-4/) · [tela v0.5.20公式リリース](https://github.com/sfumato-ai/tela/releases) · [tela公式README](https://github.com/sfumato-ai/tela/blob/main/README.md)

## 変更履歴

- 2026-12-27: 初回登録
