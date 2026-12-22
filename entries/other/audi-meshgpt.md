---
name: "MeshGPT"
genre: "other"
url: "https://github.com/audi/MeshGPT"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: APIのライセンス判定はunknownだが、READMEは非商用ライセンスと一部MITを明示する。 GitHub APIのライセンス判定はunknown。READMEでは非商用ライセンスと一部MITライセンスを明記。OSの対応範囲と推論時の必要GPUメモリは不明。 GitHub APIでライセンスを確認できていません。"
repo: "audi/MeshGPT"
stars: 466
forks: 46
open_issues: 6
size_kb: 85
language: "Python"
created: "2024-10-30"
updated: "2026-07-14"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134861427810746754"]
fetched_at: "2026-12-21T07:24:05.148384+00:00"
---

# MeshGPT

## 出来ること

- 著者によると、学習済みTransformerが幾何トークンを逐次生成し、デコーダーが三角形メッシュに変換する。椅子と机の事前学習モデルを用いた推論例がある。

## 目的・背景

- CVPR 2024論文の実装。メッシュをトークン列として扱い、幾何学的な語彙を学習する。著者は鋭いエッジと高い忠実度を特徴として挙げている。

## 依存関係

- READMEの導入手順はPyTorch 2.1.0、torchvision 0.16.0、torchaudio 2.1.0、torch-scatter、packagingおよびrequirements.txtを指定する。

## 実行条件

- READMEはCUDA 11.8向けのパッケージ取得先を指定する。推論にはチェックポイントが必要。学習例では複数GPUを使用し、ベースTransformer学習には8台以上を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従ってプロジェクト直下で依存関係を導入する。配布データとモデルをそれぞれdata/shapenetとpretrainedに配置し、椅子の例では `python inference/infer_meshgpt.py pretrained/transformer_ft_03001627/checkpoints/2287-0.ckpt beam 25` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
