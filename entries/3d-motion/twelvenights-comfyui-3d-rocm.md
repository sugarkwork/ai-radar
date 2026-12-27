---
name: "ComfyUI-3D-rocm"
genre: "3d-motion"
url: "https://github.com/TwelveNights/ComfyUI-3D-rocm"
repo: "TwelveNights/ComfyUI-3D-rocm"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-11-13"
updated: "2026-12-19"
forks: 3
open_issues: 1
commits_30d: 23
commit_cadence: "daily"
commits_90d: 33
size_kb: 1130
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマークは記載されたGPU・ソフトウェア構成での結果で、他の入力や環境への一般化は未確認。物理8 GB GPUでのペインター実行はREADMEでも未検証とされている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131282844928331909"]
fetched_at: "2026-12-27T19:46:14.955103+00:00"
---

# ComfyUI-3D-rocm

## 出来ること

- ComfyUI上で画像、スケッチとプロンプト、または複数視点画像からメッシュを生成できます。ComfyUIのMESHにbase color・metallic・roughnessを付け、Save 3D ModelノードからGLBとして保存します。既存のメッシュをHunyuan3D-2.1 Paint (ROCm)に渡してペイントする構成もREADMEに記載されています。

## 目的・背景

- AMD Radeon・Instinct GPU上で、ComfyUIのROCm PyTorchを使った3D生成とPBRペイントを行うカスタムノード集です。READMEにはCUDA専用パッケージ、ローカル拡張ビルド、Blenderのインストールは不要とあります。

## 依存関係

- 動作するAMD向けComfyUI環境と、リポジトリのrequirements.txtが必要です。READMEはWindows AMD portableまたはLinuxのROCm PyTorch環境を案内し、ComfyUI 0.48.0を全例の利用に推奨しています。

## 実行条件

- README記載のテスト構成はRX 7800 XT（16 GB、Windows AMD portable 0.48.0、torch 2.9.1+rocm7.2.1）、Radeon PRO W7900（48 GB、Linux、torch 2.10.0+rocm7.0）、MI300X VF（192 GB、Linux、ComfyUI 0.48.0、torch 2.14.1+rocm7.2）です。12 GB向けの設定例としてFP16 TripoSG、depth 8、512 view resolution、1024または2048 texture、staged=true、tile_size=256、keep_loaded=falseを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. AMD向けComfyUI環境を用意し、ComfyUI Managerで `comfyui-3d-rocm` を検索して導入するか、README掲載のWindows/Linux手順でcustom_nodesへcloneしてrequirements.txtをインストールします。
2. ComfyUIを再起動し、Templates → Extensions → comfyui-3d-rocmからテンプレートを開くか、example_workflowsのJSONをキャンバスへ読み込みます。
3. 形状だけの軽量確認にはtriposr-lightを選び、Load Imageのプレースホルダーを単一オブジェクトの画像に置き換えて実行します。GLBは `output/3d` に出力されます。
4. PBR出力にはtriposg-paintなどを使います。任意のメッシュをペイントする場合はHunyuan3D-2.1 Paint (ROCm)へ接続し、参照画像等を指定してSave 3D Modelへつなぎます。

## 変更履歴

- 2026-12-27: 初回登録
