---
name: "PhotoMaker"
genre: "image-gen"
url: "https://github.com/TencentARC/PhotoMaker"
repo: "TencentARC/PhotoMaker"
license: "unknown"
stars: 10082
language: "Jupyter Notebook"
created: "2023-12-06"
updated: "2024-10-31"
forks: 802
open_issues: 161
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10468
archived: false
flags: ["unverified"]
risk_notes: "API情報ではライセンスがunknown。README抜粋からライセンス条件と日本語を含む対応言語は確認できない。README記載の機能・効果は作者の説明であり、独立した実測結果ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:03:07.443349+00:00"
---

# PhotoMaker

## 出来ること

- 公式READMEは、追加のLoRA学習なしで人物写真をカスタマイズでき、ID忠実度や多様性、テキストによる制御を特徴として挙げている。また、コミュニティのベースモデルやLoRAモジュールと組み合わせるAdapterとして利用できると説明している。これらは作者による機能・効果の説明。

## 目的・背景

- PhotoMakerは、Stacked ID Embeddingを用いてリアルな人物写真をカスタマイズするプロジェクト。READMEでは、PhotoMaker V2を2024年7月に公開し、V1よりID忠実度を改善したと説明している。

## 依存関係

- README記載の要件はPython 3.8以上、PyTorch 2.0.0以上。導入例ではrequirements.txtとPhotoMaker本体をpipでインストールする。

## 実行条件

- READMEはV100での例として、bfloat16非対応GPUでは設定をtorch.float16に変更するよう案内し、GPUメモリの最低要件を11GBとしている。具体的な環境やモデルによる差は抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、Python 3.10のconda環境を作成し、pipを更新してrequirements.txtとPhotoMakerをインストールする。次にhuggingface_hubのhf_hub_downloadでTencentARC/PhotoMakerからphotomaker-v1.binを取得する。推論ではSDXLベースモデルを読み込み、PhotoMakerアダプターをtrigger_word="img"で読み込み、入力ID画像をload_imageで読み込んでパイプラインに渡す。プロンプトではクラス名の後にimgを置く。これはREADME上の手順であり、実用性・再現性は未確認。

## 変更履歴

- 2026-12-16: 初回登録
