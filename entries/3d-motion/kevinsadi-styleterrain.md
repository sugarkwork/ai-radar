---
name: "StyleTerrain"
genre: "3d-motion"
url: "https://github.com/kevinsadi/StyleTerrain"
repo: "kevinsadi/StyleTerrain"
license: "unknown"
stars: 4
language: "Jupyter Notebook"
created: "2023-02-23"
updated: "2023-04-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 170952
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。利用・再配布条件は確認できない。README記載の手順・機能は作者の説明に基づき、独立した実行確認はしていない。READMEだけでは傾斜マップの生成手順、依存パッケージ・バージョン、OS・ハードウェア条件、具体的な生成・タイル接続手順は特定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138409801499771179"]
fetched_at: "2026-12-31T19:33:27.672949+00:00"
---

# StyleTerrain

## 出来ること

- 標高データとRGBデータを一つの高次元表現として学習し、相互に関連した地形の高さマップと色を生成する。READMEは、複数の地形チャンクの深層特徴を組み合わせて連続する地形を作る試みと、生成器のwベクトルを勾配降下で調整してチャンク境界を整合させる実験にも触れている。

## 目的・背景

- 地域の異なる地形を手続き的に生成し、無限に続く3D地形へ活用することを目指した2023年春のプロジェクト。学習結果に均質な特徴が現れたため、学習・生成時の4×4×512定数を学習済みではなく常にランダムにする変更を行ったとREADMEに記載されている。

## 依存関係

- StyleGAN2実装を含むサブモジュールに依存する構成。READMEはサブモジュールを含めてcloneする方法を示しているが、依存パッケージやバージョンは記載していない。

## 実行条件

- ローカル実行用の構成として、前処理用コード、StyleGAN2実装、Google Colabノートブックが挙げられている。データ収集にはGoogle Earth Engineを使用したと記載。OS、ハードウェア、パッケージのバージョンはREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法は、サブモジュール込みで `git clone --recurse-submodules` してローカル構成を取得するか、Google Colabノートブックを使うこと。前処理環境のセットアップはPreprocessing内のREADMEを参照するよう案内されている。学習にはアルプスと米国内各地の、標高・RGBが対応した128×128画像1,000枚を用いたと記載されている。

## 変更履歴

- 2026-12-31: 初回登録
