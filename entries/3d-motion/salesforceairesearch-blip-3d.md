---
name: "BLIP-3D"
genre: "3d-motion"
url: "https://github.com/SalesforceAIResearch/BLIP-3D"
repo: "SalesforceAIResearch/BLIP-3D"
license: "unknown"
stars: 248
language: "Python"
created: "2026-10-01"
updated: "2026-12-22"
forks: 43
open_issues: 1
commits_30d: 22
commit_cadence: "daily"
commits_90d: 28
size_kb: 244027
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスバッジでCC BY-NC 4.0と表示している一方、取得済みGitHub API情報のlicense値はunknown。READMEの表示と実際のライセンス条件は、LICENSE.txtを含む資料で別途確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2135310627778293864"]
fetched_at: "2026-12-23T02:14:52.448172+00:00"
---

# BLIP-3D

## 出来ること

- READMEによると、同じモデルとサンプラーで、テキスト、単一画像、またはカメラ姿勢を与えない2〜4枚の画像から3Dアセットを生成する。出力はベースカラー・メタリック・ラフネスを含むテクスチャ付き `full.glb` と、形状のみの `shape.glb` / `shape.obj`。ブラウザー上のHugging Face Spaceデモも案内されている。これらはREADMEの機能説明であり、ここでは独立に実行確認していない。

## 目的・背景

- テキスト・画像・複数画像を統一した入力経路で3D生成するモデルとして説明されている。READMEは、凍結したQwen3-VL-2BとDINOv3エンコーダーの組を学習済みコネクター経由でO-Voxelの疎構造・形状・PBRマテリアル生成に接続すると記載。学習データは192万アセットと説明されている。

## 依存関係

- README記載の前提・依存: Python 3.12（3.11以上）、PyTorch 2.6.0、torchvision 0.21.0、CUDA Toolkit 12.4（拡張のビルド用）、Conda推奨。拡張としてflash-attn 2.7.3、flex_gemm、cumesh、spconv-cu124、nvdiffrast、o_voxelを列挙。学習ではFlashAttention-3も使用すると記載。

## 実行条件

- READMEはコードのテスト環境をLinuxのみとし、NVIDIA GPUを前提に挙げ、NVIDIA H200で実行したと記載している。CUDA拡張のビルドにはCUDA Toolkit 12.4が必要。WindowsではCUDA拡張なしのAMD GPU推論について別資料 `docs/WINDOWS_ROCM.md` を案内しているが、その資料本文は今回の入力に含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の導入手順（記載内容の転記。実行確認なし）:
1. `git clone https://github.com/SalesforceAIResearch/BLIP-3D.git`、`cd BLIP-3D`、`bash tools/setup_third_party.sh`
2. `conda create -n blip3d python=3.12 && conda activate blip3d`
3. `pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu124`、続けて `pip install -e .`
4. TRELLIS.2のセットアップスクリプトでコンパイル済み拡張を導入し、README記載の手順でo_voxelをインストールする。
5. `cp configs/paths.example.yaml configs/paths.yaml` としてパス設定ファイルを用意する。
ローカルデモ起動例は `python app.py --separate SS_CKPT SHAPE_CKPT TEX_CKPT`。チェックポイント等の設定詳細はREADME内の対応表を参照。

## 変更履歴

- 2026-12-23: 初回登録
