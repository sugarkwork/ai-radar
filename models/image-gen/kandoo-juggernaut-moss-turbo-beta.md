---
name: "Juggernaut Moss Turbo (Beta)"
genre: "image-gen"
url: "https://huggingface.co/Kandoo/Juggernaut-Moss-Turbo-Beta"
model: "Kandoo/Juggernaut-Moss-Turbo-Beta"
license: "apache-2.0"
downloads: 24768
likes: 20
created: "2026-11-15"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "投稿にあるGTX 1650での生成時間と、W6A8版・4Bテキストエンコーダー併用時のVRAM 2GBでの生成成功は、対象モデルの作者ページでは確認できないため投稿者の報告として扱う。設定の一部に差があり、作者ページは6 steps・CFG 1・euler_ancestral / simpleを作例条件として記載し、Samplerもeuler_ancestralを推奨している。投稿のeuler設定や起動オプションとの組み合わせは未確認。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2133112565492248819"]
fetched_at: "2026-12-26T05:13:36.149886+00:00"
---

# Juggernaut Moss Turbo (Beta)

## 出来ること

- Juggernaut MossをベースにDMD2 Turbo LoRAを統合した画像生成モデル。作者は6 steps・CFG 1での生成を説明している。ComfyUI向けにint8 ConvRot、BF16、FP8、W6A8、NVFP4、GGUF形式などを配布。ComfyUIワークフローJSONも収録されている。

## 目的・背景

- 作者はJuggernaut Moss専用の高速化LoRAを自ら学習して統合したと説明。Beta版であり、フルモデルに近い結果を目指す一方、seed間の多様性が下がりやすく、構図が安全寄り・正面寄りになる傾向や、複雑な場面で手足の誤りが出る場合を既知の制限として挙げている。これらは作者の説明であり、独立した評価ではない。

## 収録ファイル

- モデルの各量子化・精度形式、Diffusers形式のファイル群、ComfyUIワークフローを掲載。作者はint8版を最も多くテストしたBeta版の推奨形式としている。

## 実行条件

- 作者ページではComfyUIおよびDiffusers向けのファイル構成を案内。ComfyUI用int8版は公式int8ファイルと同じレイアウトで、カスタムノード不要で読み込めると作者が説明している。必要VRAMや投稿記載のGTX 1650での時間は、対象モデルのページでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者ページの作例条件は6 steps、CFG 1、euler_ancestral / simple。Samplerはeuler_ancestralを推奨している。ComfyUIワークフローJSONを利用できる。投稿記載のSteps 6〜12、euler、起動オプションの組み合わせは作者ページ上で確認できていない。

## 変更履歴

- 2026-12-26: 初回登録
