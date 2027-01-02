---
name: "ComfyUI-FL-KandinskySR"
genre: "image-gen"
url: "https://github.com/filliptm/ComfyUI-FL-KandinskySR"
repo: "filliptm/ComfyUI-FL-KandinskySR"
license: "MIT"
stars: 64
language: "Python"
created: "2026-11-27"
updated: "2026-12-01"
forks: 2
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 1573
archived: false
flags: ["unverified"]
risk_notes: "必要VRAMは16 GB推奨とREADMEにあるが、実行可否はGPU、設定、入力サイズ等に依存する。掲載された速度・画質の記述は作者の測定・評価で、独立検証ではない。ライセンス欄はリポジトリコードのMITを示す。モデル重み等の個別利用条件はREADMEの記述だけでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Machinedelusion/status/2126456400578850976"]
fetched_at: "2027-01-02T01:58:18.320963+00:00"
---

# ComfyUI-FL-KandinskySR

## 出来ること

- ComfyUIで画像をx2またはx4に超解像するカスタムノード。READMEによると、1024 px出力タイルを処理し、タイル境界をブレンドする。モデルローダーとアップスケールノードを提供し、公式4.5Bモデルまたはコミュニティの2.7B pruneを選べる。プロンプトとテキストエンコーダーは不要と説明されている。

## 目的・背景

- Kandinsky ImageSR 2.0をComfyUIから利用するための実装。READMEは、テキストタワーとcross-attentionを timestep ごとのテーブルに事前格納し、ComfyUI内のtorchとattentionでtransformerを再実装したためDiffusersは不要としている。

## 依存関係

- README記載の追加パッケージ導入手順は `pip install -r requirements.txt`。transformerはComfyUI側のtorchとattentionを利用し、Diffusersは不要。任意のtorch.compileにはTritonが必要で、Windowsでは `triton-windows` と記載。初回実行時、設定が有効ならHugging Faceからモデルを取得する。

## 実行条件

- Python 3.10以上、bf16対応NVIDIA GPU（READMEではRTX 30シリーズ以降）、16 GB VRAM推奨。READMEの作者測定では、RTX PRO 6000 Blackwell Max-Q、bf16、torch_compile有効、モデル読込済みで512×512入力をx4（2048×2048）に4.6秒。測定条件と結果はREADME記載の作者報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerで `ComfyUI-FL-KandinskySR` を検索して導入するか、README記載のGit cloneとrequirements導入を行う。ComfyUIを再起動し、`examples/kandinsky_sr_upscale.json` を読み込む。Load Imageで画像を選び、`upscale_factor` を2または4にして実行する。

## 変更履歴

- 2027-01-02: 初回登録
