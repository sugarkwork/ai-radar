---
name: "生成AI研究室(247)：Apple FLiToで写真から3D生成"
genre: "article"
url: "https://make-profit.net/2026/12/22/genai-lab-247-apple-flito-one-step-image-to-3d-gaussians-mesh-iclr-2027-arxiv-2612-29504-0-2-s-b200-3-2-s-m5-max-4-step-8-5-s-teacher-188-s-author-post-67-5-ms-2-4-s-mlx-mac-demo-apple-ml-research-lic/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "実行時間はAppleの一次資料間で異なる。Hugging FaceのモデルカードはM5 Maxで3.2秒、Appleのプロジェクトページは2.4秒と記載している。モデルカードの計測はObjaverse 50件の平均で、背景除去と保存時間を除外。記事ページは取得できず、記事本文の確認もできていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2135145451443917164"]
fetched_at: "2026-12-22T01:36:51.057301+00:00"
---

# 生成AI研究室(247)：Apple FLiToで写真から3D生成

## テーマ

- AppleのFLiToを紹介する記事。投稿に含まれる記事紹介では、1枚の写真から1ステップで3Dガウシアンとメッシュを生成するモデル、Mac向けMLXデモ、速度、ライセンスを扱っている。

## 著者の主張

- 元投稿は、公式カードの実測としてB200で0.2秒、M5 Maxで3.2秒、LiTo教師モデルで188秒と紹介し、FLiToのモデルは非商用ライセンスとしている。これらは投稿者による記事紹介の記述であり、記事本文を取得できなかったため、記事中の説明や計測条件は確認していない。

## 裏取り・注意点

- Apple公式READMEでは、FLiToは1ステップの画像から3Dへのモデルで、MacではApple siliconとmacOS 14以降のデモ環境、LinuxではNVIDIA GPU環境を案内している。Apple公式モデルカードはチェックポイント別の速度を示し、1ステップ版についてB200 0.2秒、M5 Max 3.2秒、25ステップ教師モデルについてM5 Max 188秒と記載する。計測はObjaverse 50件の平均で、入力画像から3Dガウシアン生成まで。背景除去と保存は含まず、入力は518×518。AppleプロジェクトページにはM5 Maxで2.4秒とあり、一次資料間に差がある。モデルチェックポイントはApple Machine Learning Research Model Licenseで公開。デモが利用する依存モデルには別ライセンスがあり、既定の背景除去モデルBRIA RMBG-2.0は非商用のみ。AppleはPBRメッシュ経路を作業中としている。記事ページそのものは取得できず、掲載内容・記事公開日のページ上の表示は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apple公式README: https://github.com/apple-aiml-research/ml-flito
Apple公式モデルカード: https://huggingface.co/apple/FLiTo
Apple公式プロジェクトページ: https://apple-aiml-research.github.io/ml-flito/

## 変更履歴

- 2026-12-22: 初回登録
