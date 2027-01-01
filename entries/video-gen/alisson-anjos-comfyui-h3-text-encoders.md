---
name: "ComfyUI-H3-Text-Encoders"
genre: "video-gen"
url: "https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders"
repo: "alisson-anjos/ComfyUI-H3-Text-Encoders"
license: "GPL-3.0"
stars: 94
language: "Python"
created: "2026-11-26"
updated: "2026-12-07"
forks: 9
open_issues: 1
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 67321
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は方式全体を「学習もLoRAもなし」「線形変換」と説明しているが、READMEは推奨pk_lora系に学習済みProjectionとRank-32 Text Encoder LoRAが含まれると明記している。ゼロ学習の方式は別のpk_ridge系として掲載されている。 依存パッケージの一覧は提示されたREADME本文で確認できない。README掲載の品質指標・効果は作者による説明。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/nagi_aiwatch/status/2126182235850318294"]
fetched_at: "2027-01-01T19:48:37.426092+00:00"
---

# ComfyUI-H3-Text-Encoders

## 出来ること

- ComfyUIでMiniMax-H3（T2VA、FL2VA、Ref2VA）のconditioning encoderとして、Qwen 3.5、Qwen 3.8、Gemma 4、Inkling-2-Miniなどのテキストエンコーダーを使うためのカスタムノード。READMEはpk_lora_vision、pk_lora、pk_ridge系のキーを案内している。

## 目的・背景

- MiniMax-H3向けのconditioningに、別のLLM/VLMテキストエンコーダーを利用する。READMEによれば、pk_lora系には学習済みProjectionとRank-32 Text Encoder LoRAが含まれる。pk_ridge系はゼロ学習のPlato's Key方式として別に掲載されている。

## 依存関係

- 提示されたREADME本文では、必要な依存パッケージの一覧を確認できない。

## 実行条件

- ComfyUIカスタムノードとして利用する。READMEは、vis_loraおよびHF loaderのvision機能にはカスタムノードv0.4.2以降が必要と記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってリポジトリをComfyUIのcustom_nodesに配置し、ComfyUIを再起動する。対応するテキストエンコーダーを読み込み、PlatosKeyPatchCLIPなどのノードと対応する事前キャリブレーション済みキーを使う。

## 変更履歴

- 2027-01-01: 初回登録
