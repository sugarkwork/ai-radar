---
name: "Revelio"
genre: "image-gen"
url: "https://github.com/chih-hao-lin/revelio"
repo: "chih-hao-lin/revelio"
license: "Apache-2.0"
stars: 36
language: "Python"
created: "2026-12-03"
updated: "2026-12-08"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 380
archived: false
flags: ["unverified"]
risk_notes: "未確認：README記載の品質・速度・GPUメモリ・未編集部分の保持効果は独立検証していない。動画LoRAは挿入・置換編集で学習され、その他の編集は信頼性が下がる可能性があるとREADMEに記載。動画は704×384・73フレーム（24 fps）で処理される。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2130869362102026569"]
fetched_at: "2026-12-28T06:16:57.286647+00:00"
---

# Revelio

## 出来ること

- 画像はFLUX.2 [klein] 9BまたはFLUX.1 Kontext [dev]、動画はLTX-2.5上のEditAnything v2を使って指示編集できる。編集マップを予測し、選ばれたトークンだけを再生成して、残りは入力からコピーする設計。CLI、Python API、ComfyUIカスタムノードに対応し、編集マップや任意マスクで範囲を指定できる。これらの機能説明と効果はREADMEの記載で、独立検証はしていない。

## 目的・背景

- 論文「Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps」の実装。入力全体を再生成する代わりに、指示で変更するトークンを先に予測し、その部分のみ編集する構成を示す。

## 依存関係

- README記載：Python 3.10以上、PyTorch 2.8以上。動画編集にはtorchaudioと`.[demo,video]`またはComfyUI向けの`.[video]`追加依存が必要で、video extraは公式LTX-2パッケージを導入する。PyTorchはCUDA版に合う公式インデックスから導入する手順。

## 実行条件

- Hugging Faceへのログインと、利用する基盤モデルのライセンス承諾が必要。重みは初回利用時にダウンロードされる。README記載の目安はKlein-9Bで約42 GB、Kontextで約41 GBのGPUメモリ、EditAnythingは編集中に約30 GB。これらはREADMEの報告値で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：リポジトリをcloneし、Python 3.10のconda環境を作成。CUDAに合うPyTorch（2.8以上）を導入し、`pip install -e ".[demo]"`を実行する。動画編集では`pip install -e ".[demo,video]"`を使う。利用するHugging Face基盤モデルのページでライセンスを承諾してから`hf auth login`。画像例：`revelio-edit --weights chih-hao-lin/revelio-klein-9b --image input.jpg --prompt "Add a hot air balloon in the sky" --seed 0 --out out/`。動画例：`revelio-edit --weights chih-hao-lin/revelio-ltx2-editanything --video input.mp4 --prompt "Add an elephant walking along the road." --seed 0 --out out/`。

## 変更履歴

- 2026-12-28: 初回登録
