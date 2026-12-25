---
name: "Plenoxels — Radiance Fields without Neural Networks"
genre: "link-asset"
url: "https://alexyu.net/plenoxels/"
pricing: "free"
pricing_detail: "公式ページから公開GitHub実装へリンク。リポジトリはBSD-2-Clauseライセンス。ページに有料プランの記載なし。"
signup_required: false
flags: ["unverified"]
risk_notes: "公式READMEではLinuxのみテスト済みで、Windowsは未サポート。11分・NeRF比約100倍は著者らが報告した実験上の値で、手元の環境での所要時間や品質は未確認。"
type: "link"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2135842891582865684"]
fetched_at: "2026-12-24T11:44:44Z"
---

# Plenoxels — Radiance Fields without Neural Networks

## 目的

- 校正済みの複数画像から疎なボクセルグリッドの放射場を最適化し、撮影画像にない視点の描画を行う研究手法と実装を紹介する。

## 何ができるか

- 各ボクセルに密度と球面調和係数を持たせ、レイ上のサンプル点で近傍係数を三線形補間して色と不透明度を計算し、微分可能なボリュームレンダリングで合成する。訓練画像とのMSE再構成損失と全変動正則化を用いて係数を最適化する。公式READMEには独自画像セット向けのCOLMAP前処理、学習、チェックポイントからの画像・スパイラル描画手順がある。作者らは単一GPUで典型的に11分、NeRF比で約100倍の高速化を報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 公式実装svox2はBSD-2-Clause。論文・サンプル画像や学習データは別扱い。（確認日: 2026-12-25、出典: https://github.com/sxyu/svox2）
商用利用: 実装コードは条件付きで商用利用・再配布可。（確認日: 2026-12-25、出典: https://github.com/sxyu/svox2）
クレジット表記: ソース再配布時は著作権表示・条件・免責条項を保持。バイナリ再配布時は文書等に同内容を収録。（確認日: 2026-12-25、出典: https://github.com/sxyu/svox2）
対応ファイル形式: 実装のレンダリング入力はチェックポイント（.npz）。Blender用モデルの配布ではない。（確認日: 2026-12-25、出典: https://github.com/sxyu/svox2）

## 料金

- 公開GitHub実装のREADMEにBSD-2-Clauseライセンスが表示されている。料金の記載は公式ページに見当たらない。

## 登録の要否

- 公式ページと公開GitHubリポジトリの閲覧にアカウント登録は示されていない。

## 変更履歴

- 2026-12-24: 初回登録
