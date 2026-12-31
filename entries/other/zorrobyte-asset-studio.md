---
name: "asset-studio"
genre: "other"
url: "https://github.com/zorrobyte/asset-studio"
flags: ["unverified"]
risk_notes: "GPU・OSなどの実行条件はREADME記載の構成です。別環境での動作や、記載された生成品質・速度の再現性は独立に確認されていません。"
repo: "zorrobyte/asset-studio"
stars: 75
forks: 12
open_issues: 20
size_kb: 76488
language: "Python"
created: "2026-09-13"
updated: "2026-09-15"
archived: false
license: "0BSD"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138613648478380412"]
fetched_at: "2026-12-31T19:27:09.668327+00:00"
---

# asset-studio

## 出来ること

- READMEによると、文章から参照画像、高詳細モデル、指定ポリゴン数に最適化したGLB、ベイク済みPBRテクスチャ、LOD、衝突用メッシュ、プレビューを生成します。出力には元の高詳細モデルとジョブ設定・結果を記録するmanifestも含まれます。Blenderで比較シーンを開くCLI手順も記載されています。

## 目的・背景

- READMEでは、ゲーム向け3D素材をローカル環境で作成し、三角形数やテクスチャ予算を指定して最適化するツールとして説明されています。

## 依存関係

- README記載の構成は、Windows 11、NVIDIA RTX 5090（32 GB）、NVIDIA GPU対応のDocker Desktop（WSL2）、約120 GBの空きディスク容量です。TRELLIS.2由来のベースイメージを一度ビルドし、モデルウェイト約105 GBをDockerボリュームに配置します。ホスト側CLIには標準のPython 3が必要とされています。

## 実行条件

- README記載の基準構成はWindows 11とRTX 5090です。Docker DesktopのWSL2バックエンドを使い、CUDA・PyTorch・Blender・モデルはコンテナ内に配置します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellで `scripts\bootstrap.ps1` を実行してイメージを構築しウェイトを取得、続けて `scripts\start.ps1` でサービスを起動します。`python cli\assetctl.py doctor` で環境を確認します。生成例は `python cli\assetctl.py generate "Stylized industrial water pump station with copper pipes" --style mobile_factory --quality quality --seed 12345 --height-m 2.0 --triangles 12000 --texture 2048 --wait --download out\pump` です。既存ジョブの再最適化には `python cli\assetctl.py retry <job_id> --from-stage blender --triangles 20000 --texture 2048 --wait` を使います。

## 変更履歴

- 2026-12-31: 初回登録
