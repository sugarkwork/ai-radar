---
name: "3D Photography using Context-aware Layered Depth Inpainting"
genre: "article"
url: "https://shihmengli.github.io/3D-Photo-Inpainting/"
published: "2020-06-16"
flags: ["unverified"]
risk_notes: "研究論文・プロジェクトページに記載された方法と作者らの評価であり、独立した実機検証ではない。公開READMEが示す実行環境はLinux（Ubuntu 18.04.4 LTSでテスト）、Anaconda、Python 3.7、PyTorch 1.4.0と依存パッケージで、現在の環境での再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2137488738645311690"]
fetched_at: "2027-01-01T22:44:39.250737+00:00"
---

# 3D Photography using Context-aware Layered Depth Inpainting

## テーマ

- 単一のRGB-D画像から、視点変更時に見える遮蔽領域の色と深度を補完した層状深度表現を作り、視差を伴う新規視点を描画する3D写真技術の研究解説。

## 著者の主張

- 著者らは、画素間の接続関係を明示するLayered Depth Image（LDI）を用い、深度境界を単位として周辺の文脈領域から色・深度・深度境界を反復的に補完する手法を提案している。論文では、単一RGB画像から事前学習済み深度推定器で深度を得る構成にも触れ、幅広い日常画像で評価し、既存手法よりアーティファクトが少なかったと報告している。これは論文著者の説明・評価であり、独立実測ではない。
公式コードREADMEの手順は、`.jpg`を`image`へ置いて`python main.py --config argument.yml`を実行するもの。MiDaSによる深度マップ、任意のPLYメッシュ、zoom-in・swing・circle・dolly zoomの動画を出力でき、深度PNGを手動編集して入力に使う設定も記載されている。

## 裏取り・注意点

- 公式プロジェクトページとCVPR 2020論文で著者、手法、研究上の説明を確認。公式リポジトリREADMEで入力・出力・実行条件を照合した。READMEの記載環境はLinux（Ubuntu 18.04.4 LTSでテスト）、Anaconda、Python 3.7、PyTorch 1.4.0およびrequirements.txt記載の依存関係。処理時間の目安としてREADMEは計算資源により約2〜3分と記す。現行環境での動作や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [公式プロジェクトページ](https://shihmengli.github.io/3D-Photo-Inpainting/)、[CVPR 2020論文](https://openaccess.thecvf.com/content_CVPR_2020/papers/Shih_3D_Photography_Using_Context-Aware_Layered_Depth_Inpainting_CVPR_2020_paper.pdf)、[公式コードREADME](https://github.com/vt-vl-lab/3d-photo-inpainting/blob/master/README.md)

## 変更履歴

- 2027-01-02: 初回登録
