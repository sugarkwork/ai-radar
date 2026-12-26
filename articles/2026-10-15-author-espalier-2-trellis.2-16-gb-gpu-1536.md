---
name: "Espalier-2: TRELLIS.2を16 GB GPUで1536解像度実行"
genre: "article"
url: "https://over-yonder.tech/games/espalier/"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "記事は2026-10-15公開のEspalier-2を説明する一方、確認時点のリンク先READMEはEspalier-2.1の別パイプライン（Hunyuan3D-2.1、TRELLIS.2はテクスチャ工程）を記載している。記事記載の手順・性能値が現行READMEの版にも当てはまるかは確認できない。記事のGPU使用量・所要時間・出力同等性は著者の報告で、独立実測ではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132838087923261812"]
fetched_at: "2026-12-26T08:47:09.740244+00:00"
---

# Espalier-2: TRELLIS.2を16 GB GPUで1536解像度実行

## テーマ

- TRELLIS.2の1536ボクセル解像度パイプラインを16 GB GPUで動かすため、形状・テクスチャのデコードとGLB書き出しのメモリ使用を抑えるEspalier-2の実装を解説する。高解像度段階のタイル分割、重みの段階的ロード、メッシュ抽出・リメッシュのチャンク処理が扱われる。

## 著者の主張

- 著者は、後半のデコーダ段階を周辺ボクセルを含むタイル単位で処理し、中心領域だけを採用する方法や、書き出し処理をチャンク化して中間メモリを解放する方法を説明している。記事ではRTX 5070 Ti上での生成時ピークが猫投石機で11.9～12.0 GiB、水 potで13.0 GiB、生成時間がそれぞれ約4.5～4.6分、10.5分と報告されている。これらは記事の著者による報告値。

## 裏取り・注意点

- 記事にはタイル処理のPythonコード例と、タイル幅・マージンによるデコード差の比較が掲載されている。リンク先の現行READMEはEspalier-2.1を名乗り、形状生成にHunyuan3D-2.1を使いTRELLIS.2をPBRテクスチャ工程に使う構成を記載しており、記事のEspalier-2の説明とは版および構成が異なる。したがって記事の手順・性能報告を現行版で再現できるかは未確認。記事内の測定・同等性の主張も独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者の技術記事（公開日 2026-10-15）: https://over-yonder.tech/games/espalier/
作者のGitHubリポジトリREADME（確認時点のEspalier-2.1）: https://github.com/overyonder/espalier

## 変更履歴

- 2026-12-26: 初回登録
