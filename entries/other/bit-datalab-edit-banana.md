---
name: "Edit Banana"
genre: "other"
url: "https://github.com/BIT-DataLab/Edit-Banana"
repo: "BIT-DataLab/Edit-Banana"
license: "AGPL-3.0"
language: "Python"
created: "2026-01-16"
updated: "2026-11-20"
forks: 355
open_issues: 38
commit_cadence: "monthly"
size_kb: 88099
archived: false
flags: ["unverified"]
risk_notes: "READMEはGitHub版がWebサービスより遅れていると明記している。README内の効果説明・デモは作者側の説明で、独立した実機検証ではない。"
stars: 5520
commits_30d: 0
commits_90d: 7
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2132038061626392931"]
fetched_at: "2026-12-27T05:16:13.196266+00:00"
---

# Edit Banana

## 出来ること

- 画像（PNG/JPG/BMP/TIFF/WebP）から、個別に編集できるDrawIO XMLを生成するツール。READMEではSAM 3による図表要素のセグメンテーション、マルチモーダルLLMによる抽出、OCRと数式認識を組み合わせる構成を説明している。

## 目的・背景

- 固定された図表画像を、要素ごとに選択・編集できる形式へ変換することを目的としている。レイアウト、色、階層、線・矢印、文字の保持はREADMEにある作者側の説明で、独立検証は未確認。

## 依存関係

- READMEの記載: Python 3.10以上。SAM 3、Tesseract OCR、Pix2TextおよびマルチモーダルLLMを使用する構成。CUDA GPUを推奨と記載。詳細な依存パッケージや各モデルの導入条件は、この入力に含まれるREADME範囲から確認できない。

## 実行条件

- READMEのバッジにPython 3.10以上、CUDA GPU推奨とある。WebサービスとGitHub版には機能・性能の差があるとREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある最小の利用案内は、オンラインデモに画像をアップロードして編集可能なDrawIO XMLを得る方法。GitHub版のローカル導入・実行コマンドは、提供されたREADME本文の範囲から確認できない。

## 変更履歴

- 2026-12-27: 初回登録
