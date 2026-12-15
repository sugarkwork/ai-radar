---
name: "Inkling 2 Mini-3D-Coder"
genre: "3d-motion"
url: "https://huggingface.co/ccore/Inkling-2-Mini-3D-Coder"
model: "ccore/Inkling-2-Mini-3D-Coder"
license: "apache-2.0"
downloads: 305846
likes: 282
created: "2026-11-29"
updated: "2026-11-30"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2127208404653601021"]
fetched_at: "2026-12-15T08:15:31.466586+00:00"
---

# Inkling 2 Mini-3D-Coder

## 出来ること

- 配布者は、文章からThree.jsのインタラクティブなシーンを生成し、ブラウザーで開ける単体HTMLを出力するモデルと説明している。LoRAとベースモデルの比較では、19シーン・75組の同一プロンプト/seedで平均34.7%の生成トークン削減を報告している。これは配布者の評価結果であり、シーンごとに差があり、プロンプトへの適合性の評価には出力の確認が必要とされる。

## 目的・背景

- 配布者はThinking Machines LabのTinkerでInkling 2 MiniをLoRA微調整した独立実験として公開。3Dシーン構築に使う生成トークン数を減らし、限られたコンテキスト内でHTML出力を完了しやすくすることを狙っている。

## 収録ファイル

- epoch 5のGGUF量子化版Q4_K_M、Q8_0、F16、マージ済みBF16 Safetensors、単体LoRAアダプターを掲載。任意の画像入力向けに、別ファイルのBF16画像プロジェクターも案内されている。

## 実行条件

- Hugging Faceのモデルページには、llama.cpp、vLLM、Ollamaなどを使う実行例が掲載されている。Q4_K_Mの短いCPU生成確認は配布者が実施したと記載。GGUFは比較後に更新する可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例では、llama.cppをインストール後、`llama serve -hf ccore/Inkling-2-Mini-3D-Coder:Q4_K_M`でローカルサーバーを起動するか、`llama cli -hf ccore/Inkling-2-Mini-3D-Coder:Q4_K_M`でCLI推論する。Three.jsシーン生成では、配布ページ記載のシステムプロンプトを使い、Three.js r160のcore ES moduleのみを使用し、カメラ操作をHTML内に実装するよう指定。シーン説明をユーザーメッセージに入れ、生成HTMLを`index.html`として保存してブラウザーで開く。

## 変更履歴

- 2026-12-15: 初回登録
