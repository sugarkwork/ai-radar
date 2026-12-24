---
name: "GlyphAtlas: Disentangling Stroke Detail from Layout for Scene Text Synthesis"
genre: "article"
url: "https://arxiv.org/abs/2611.20192"
published: "2026-11-15"
flags: ["unverified"]
risk_notes: "unverified。掲載は論文・著者の記述に基づき、こちらで実機動作や再現性を確認していない。論文のベンチマーク結果は著者報告であり、利用環境での品質を保証しない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123015867743207851"]
fetched_at: "2026-12-24T02:39:47.443071+00:00"
---

# GlyphAtlas: Disentangling Stroke Detail from Layout for Scene Text Synthesis

## テーマ

- シーン画像内の文字を生成・編集する研究。著者らは、文字の配置と大まかな形をglyph imageに保ち、文字や単語を別セルに描いたglyph atlasから細かなストローク情報を与えるGlyphAtlasを提案している。各領域が対応するatlasセルを参照するatlas-anchored attentionにより、レイアウトと字形の細部を分けて扱う。

## 著者の主張

- 論文では、AnyText-benchmark、TextOCR、Total-Text、ReCTSで比較手法中の高い文字精度を報告し、タスク固有の学習に含まれない文字体系へのゼロショット転移も報告している。プロジェクトページによると、コード、重み、1.5M規模のシーン文字画像データセットを公開。これらは著者らの説明・評価結果である。

## 裏取り・注意点

- 論文の手法説明と著者のプロジェクトページを確認。公式READMEのQuickstartにはLinux、Python 3.10、CUDA 12.1が記載され、FLUX.1-Fill-devへのアクセスとHugging Face認証が必要とされている。投稿で述べる小領域の改善値9.6ポイント、出力物の詳細は今回確認した論文ページの本文表示からは照合できなかったため、ここでは記載していない。実機での動作・再現性は未確認。

対応言語: 著者らはGlyphAtlas-Biを中国語・英語のサブセットで学習し、日本語・韓国語・アラビア語の編集評価で、言語固有の追加学習なしに比較手法中の最高ACCを報告。これは論文記載の評価範囲であり、すべての文字や入力条件での対応を意味しない。（出典: https://fr0zencrane.github.io/project-glyphatlas/）
日本語対応: 日本語文字編集をゼロショット評価したと著者らは説明。日本語の全文字・書体・画像条件での性能は確認できない。（出典: https://fr0zencrane.github.io/project-glyphatlas/）

## 出典

- 論文（2026-11-15提出）: https://arxiv.org/abs/2611.20192
著者プロジェクトページ: https://fr0zencrane.github.io/project-glyphatlas/
著者の公式コードREADME: https://github.com/Fr0zenCrane/GlyphAtlas

## 変更履歴

- 2026-12-24: 初回登録
