---
name: "BlenderFORGE: Blenderシーン編集エージェントの学習フレームワーク"
genre: "article"
url: "https://sensetime-fvg.github.io/BlenderFORGE/"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "公開リポジトリのREADMEでは、Blenderサンドボックス、学習コード、チェックポイント、データセット等がリリースチェックリスト上の項目として記載されており、公開状況を記事の説明だけから利用可能と判断できない。記事・論文の評価結果は著者らの報告であり、独立した実測ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123234808524386376"]
fetched_at: "2026-12-24T11:55:26.970676+00:00"
---

# BlenderFORGE: Blenderシーン編集エージェントの学習フレームワーク

## テーマ

- BlenderシーンをPythonコードで編集するマルチモーダルエージェントのための、データ生成・実行環境・学習を組み合わせたBlenderFORGEを紹介するプロジェクト記事。

## 著者の主張

- 著者らは、物体配置、シェイプキー編集、照明調整、マテリアル変更を対象に、軌跡を使った教師あり微調整と、複数ターンのフィードバックを使う強化学習を行ったと説明している。記事はQwen3-VL-8Bが基礎モデルを上回ったと報告し、結果表にはQwen3-VL-8BおよびQwen3.5-9Bの比較を掲載している。

## 裏取り・注意点

- プロジェクトページとarXivの論文情報で、4つのタスク、Blender Pythonによる編集、分離されたBlenderサンドボックス、軌跡ベースの教師あり学習と複数ターンのAgentLoop-RLを確認した。結果は著者らの評価として記載されており、独立検証済みとは扱わない。公式GitHub READMEはデータ生成パイプラインの一部を記載する一方、サンドボックス、学習コード、チェックポイント、データセットなどをリリースチェックリストに掲げているため、記事にある機能の説明と各配布物の現時点での利用可能性は区別が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- プロジェクトページ: https://sensetime-fvg.github.io/BlenderFORGE/ ; 公開日確認および論文概要: https://arxiv.org/abs/2611.10768 ; 公式README: https://github.com/SenseTime-FVG/BlenderFORGE

## 変更履歴

- 2026-12-24: 初回登録
