---
name: "MAVE: Reconstructing Editable 3D Blockouts from Film Shots"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.22464"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "スコアやAPI費用などの数値は著者による評価報告で、独立実測ではない。元投稿時点の「コードとデータセットの公開待ち」という説明は現状と異なり、公式リポジトリではコードとMAVEBench注釈が公開済み。映画映像は研究用途の申請制で、MAVEData-3Kは未公開。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123174417781977382"]
fetched_at: "2026-12-24T09:14:49.169520+00:00"
---

# MAVE: Reconstructing Editable 3D Blockouts from Film Shots

## テーマ

- 映画のショットから、カメラ移動・人物動作・空間配置を含む編集可能な3Dブロックアウトを再構成するMAVEの研究論文。出力はBlenderシーンとフレーム対応のブロックアウト動画。

## 著者の主張

- 著者らは、共有されたメートル座標系でカメラ・人物動作・幾何学的根拠を推定し、エージェントが編集可能なシーンを構築、プログラムによる不整合検出で反復修正する手法を説明している。50ショット・416キーフレームのMAVEBenchで、3つのエージェントについてベースラインより27.5〜41.1ポイント向上し、DeepSeek-1017構成は73.2点、ショット当たり平均API費用0.054米ドルと報告。これらは論文中の著者報告値。

## 裏取り・注意点

- arXivの書誌情報で2026-11-17提出を確認。論文の概要と手法は一次資料で確認した。著者の公式GitHub READMEは、コードとMAVEBench注釈の公開を記載している。元投稿時の公開待ちという記述は現在のREADMEと食い違う。映画映像は研究用途の申請制で、MAVEData-3KはREADME上で公開予定。実用性や再現性を独立に検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2611.22464
公式リポジトリREADME: https://github.com/yfChang-cv/MAVE

## 変更履歴

- 2026-12-24: 初回登録
