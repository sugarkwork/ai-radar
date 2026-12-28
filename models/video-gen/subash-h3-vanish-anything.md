---
name: "H3 Vanish Anything"
genre: "video-gen"
url: "https://huggingface.co/subash/H3-Vanish-Anything"
model: "subash/H3-Vanish-Anything"
license: "other"
downloads: 1735
likes: 62
created: "2026-12-27"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "配布者の例と説明に基づく内容で、独立した実機検証は未確認。配布ページによるとライセンス契約はEU、英国、韓国、米国を対象としていないため、利用地域と条件を確認すること。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hiwise_aigc/status/2137372966224887957"]
fetched_at: "2026-12-28T13:29:04Z"
---

# H3 Vanish Anything

## 出来ること

- MiniMax H3用のLoRAで、動画内で指定した人物、動物、物体、ロープ、煙、粉じん、火花、雪などの除去を想定する。配布ページの例ではマスクを描かず、文章で対象を指定する。生成結果の背景はモデルが補完したもので、実際の背景とは限らない。

## 目的・背景

- 配布者は、動画から指定対象を除去するためのLoRAとして公開している。学習データは実写映像と、3D小物・人物・動物や煙、雨、雪などを加えた対応ペア971組と説明されている。

## 収録ファイル

- LoRA重み `h3_vanish_anything.safetensors`、ComfyUIワークフロー `H3_Vanish_Anything_workflow.json`。配布ページは学習元クリップの作者一覧が `credits/` にあると記載。

## 実行条件

- ComfyUI上のMiniMax H3 Ref2VA用。通常のtext-to-videoモデルでは動作しないと配布者が明記。ワークフローはVideoHelperSuiteノードを最終工程で必要とし、基盤モデル用ファイルとしてBF16のRef2VA、Qwen3-VL、動画VAEを挙げる。配布者の記載では96 GB GPUでテストし、それより小さいGPUは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. `h3_vanish_anything.safetensors` を `ComfyUI/models/loras` に配置する。2. `H3_Vanish_Anything_workflow.json` を読み込み、VideoHelperSuiteノードを用意する。3. クリップを選び、`Remove the ...` 形式で対象を指定して実行する。配布者の開始例はstrength 1.6。濃い煙・粉じん・雪、または対象が残る場合は2.0まで上げる案がある。高strengthでは周辺物まで消す可能性がある。入力解像度は672×384〜1024×576、フレーム数は39または73、ステップ数は試行時12・仕上げ時25を配布者が案内。長尺の細い物体は残る場合があり、合成では対象があった部分だけ結果を使い、他の部分は元映像を保持する方法を提案している。

## 変更履歴

- 2026-12-28: 初回登録
