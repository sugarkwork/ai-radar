---
name: "SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video"
genre: "article"
url: "https://arxiv.org/html/2611.25340"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "著者らはコード、指示、再利用ライブラリ、シーンの公開を予定すると記載しているが、この確認では公開物の現状や利用条件を確認していない。投稿文の「公式の100シーンファイルがダウンロード可能」という記述も論文本文だけでは確認できない。費用は論文記載の出力トークン単価を用いた推定で、視覚モデル・フィッティング・レンダリングの計算費用を含まない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BoboShouyu/status/2138853219916730550"]
fetched_at: "2027-01-01T10:48:29.924660+00:00"
---

# SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video

## テーマ

- 単一の実写または生成動画から、個別に編集できるメッシュオブジェクト、マテリアル、照明、対応する動きのデータを含むBlenderシーンを再構成する研究システム。

## 著者の主張

- 著者らの説明では、共有カメラ・深度・セグメンテーション推定を基に複数のエージェントがパラメーター付きBlender生成プログラムを作り、可視性と形状適合に応じた詳細度選択、シーン全体での検査とレンダー比較を行う。未観測面や細部は推定補完として記録する。論文は100シーンで評価し、比較対象に対する画面一致度などの改善を報告している。出力トークン費用は1シーンあたり18〜111米ドル、中央値47米ドルと算出し、視覚モデル等の計算費用は含まないとしている。

## 裏取り・注意点

- arXiv掲載の論文本文で、手法、100シーンの評価、費用算出の範囲、およびコード・指示・ライブラリ・シーンを公開予定との記載を確認した。これらの性能・費用は論文著者の報告であり、独立した再現確認ではない。論文は未観測部分を推定として扱うことを明記している。公開済み配布物やそのライセンス・利用条件は、この確認では特定できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video](https://arxiv.org/html/2611.25340) — arXiv HTML（v1、2026-11-19）。

## 変更履歴

- 2027-01-01: 初回登録
