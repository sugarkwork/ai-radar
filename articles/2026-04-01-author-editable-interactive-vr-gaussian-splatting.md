---
name: "Editable Interactive VR Gaussian Splatting"
genre: "article"
url: "https://editgaussianvr.github.io/"
published: "2026-04-01"
flags: ["unverified"]
risk_notes: "記事にはヘッドセット実演動画や失敗例の動画が見つからない旨の表示があり、本文で述べる実装・効果・実演結果は独立確認できていない。記事内でのコード、素材、配布物の提供も確認できない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138304119123181833"]
fetched_at: "2026-12-30T23:49:26.121932+00:00"
---

# Editable Interactive VR Gaussian Splatting

## テーマ

- 3D Gaussian Splatting（3DGS）シーンを編集し、UnityベースのVR viewerで閲覧するための著者らの統合パイプラインを紹介するプロジェクト記事。

## 著者の主張

- 記事によると、Mini-Splattingで初期化したVR-Splatを基礎再構成に使い、StyleGaussianによる参照画像スタイル転送、EditSplatによるテキスト編集、Gaussian Groupingによるオブジェクトの除去・着色を行う。結果をInria 3DGS PLY形式に揃え、Unity VR viewerに読み込む構成。Gaussian Grouping経路では、除去後の穴をLaMaベースの背景inpaintingで補う選択肢も記載されている。記事はさらに、複数視点で編集結果がずれる問題や、冗長なGaussianによるVRAM増加・poppingなど、試した方法の失敗も報告している。

## 裏取り・注意点

- 上記は著者本人のプロジェクトページにある説明・報告であり、独立実測ではない。ページ上ではヘッドセット実演動画や複数の失敗例動画が見つからない旨が表示される。再現手順の概略は記載されているが、利用コード、具体的な環境構築条件、配布素材はページから確認できず、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apoorva Kulkarni、Vinayak Gupta「Editable Interactive VR Gaussian Splatting」プロジェクトページ。https://editgaussianvr.github.io/

## 変更履歴

- 2026-12-31: 初回登録
