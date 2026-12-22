---
name: "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training"
genre: "article"
url: "https://arxiv.org/abs/2612.29510v1"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "unverified。論文の著者報告に基づく内容で、実用性・再現性は未確認。RTX 5090での学習時間・品質比較は論文記載の実験結果であり、独立実測ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dansanburu/status/2135134618307403792"]
fetched_at: "2026-12-22T04:16:08.476591+00:00"
---

# InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training

## テーマ

- InstantGSは、複数視点画像から3D Gaussian Splatting（3DGS）のシーン表現を最適化する学習工程を短縮する手法。完成後の1フレームの描画時間ではなく、シーンごとの学習時間を対象とする。

## 著者の主張

- 論文では、学習中に蓄積した統計を使い、細分化が必要な箇所に選択的にGaussianの子を作成し、削除による損失増加の推定値が小さいGaussianを剪定する。GPU上の処理融合、CPU-GPU同期や不要計算の削減、CUDA Graphs、複数視点の一括処理なども組み合わせる。著者らは単一のRTX 5090で、3ベンチマークの平均学習時間が0.31～0.60秒となり、比較手法に対して同程度の描画品質を保ったと報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- 対象資料はarXivのInstantGS v1。手法の説明と実験条件・結果は論文本文で確認した。プロジェクトページへのリンクはあるが、今回そのページの内容は取得できず、実装や追加の実行手順は確認できていない。論文の実験結果を独立に再現したものではなく、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training（arXiv:2612.29510v1） https://arxiv.org/abs/2612.29510v1

## 変更履歴

- 2026-12-22: 初回登録
