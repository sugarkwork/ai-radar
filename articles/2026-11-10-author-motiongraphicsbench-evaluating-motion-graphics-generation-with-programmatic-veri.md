---
name: "MotionGraphicsBench: Evaluating Motion Graphics Generation with Programmatic Verification"
genre: "eval"
url: "https://huggingface.co/blog/figma-ai/motion-graphics-bench"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "記事に記載されたベンチマーク結果と検証精度は著者らの報告。独立した再現実験として確認したものではない。記事は2026-12-05時点の評価集計として52設定・36モデルを記載し、冒頭の投稿文にある32モデル・47設定とは集計が異なるため、本文では記事の更新後の数値を採用する。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125930067775599054"]
fetched_at: "2026-12-31T11:06:01.318567+00:00"
---

# MotionGraphicsBench: Evaluating Motion Graphics Generation with Programmatic Verification

## テーマ

- 静的なSVGイラストと自然言語のモーション編集指示を入力し、既存要素の外観を保ちながら指示どおりにアニメーションできるかを評価するMotionGraphicsBenchの設計、検証プログラム、評価結果を解説する。

## 著者の主張

- 著者らは、100タスク・17種類のアニメーション要件を含むベンチマークと、タスクごとの決定的で人が読める検証プログラムを構築したと説明する。記事では36モデルの52設定を評価し、最高pass@1は78.0%、全設定の平均は33.8%と報告。人間判断との比較では、保留した180件に対する検証プログラムの一致率を93.3%と報告している。Qwen3.8-27BのGRPO微調整実験では、10件の保留タスクでpass@1が30.31%から52.19%に上がったと記載する。

## 裏取り・注意点

- 記事にはタスクの作成、SVGフレームへの描画、検証チェックの構築と評価、利用手順の説明がある。結果は著者らの実験報告であり、ここでは独立再現していない。記事内の数値は記事記載時点のモデル・設定・評価条件に基づく。本文中で、検証プログラムにも人間判断との不一致があること、保留評価は180件であることが説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者 Jiaju Ma、Ashvini Kumar Jindal、Chuhua Wang、Sumithra Bhakthavatsalam。FigmaおよびStanford University。公式記事にはベンチマーク、コード、論文へのリンクと利用手順が掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
