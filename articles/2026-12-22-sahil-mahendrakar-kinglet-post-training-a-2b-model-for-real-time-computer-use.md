---
name: "Kinglet: Post-training a 2B model for real-time computer use"
genre: "article"
url: "https://www.sahilmahendrakar.com/writings/kinglet"
published: "2026-12-22"
author: "Sahil Mahendrakar"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135609285984104956"]
fetched_at: "2026-12-23T22:10:56.708284+00:00"
---

# Kinglet: Post-training a 2B model for real-time computer use

## テーマ

- 発話の途中で操作を開始できるローカルGUI操作モデルKingletの追加学習。macOS Accessibility APIの画面情報をテキストとして取得し、発話済みの単語ごとに操作・待機・引き継ぎを判断する。MiniLMベースの23Mゲートが候補を16件に絞り、Liquid d1-2BのLoRAアダプターが操作を選ぶ。

## 著者の主張

- ゲートの比較処理は約3ms。学習では教師モデルに画面上の操作を求める発話例を生成させ、別モデルが意図した操作を選べた例を残し、単語ごとの途中入力に分割した。ゲートを全体微調整し、操作モデルは基盤重みを固定してLoRA rank 16で学習。「not yet」を学習ラベルに加えたことで早期の正しい操作が増えたという。356命令・12画面の盲検評価では87%、未追加学習のd1-2Bは70%、発話終了を待つ大規模モデルは89%と報告。

## 裏取り・注意点

- 記事本文と公式のkinglet-training READMEを確認。学習コードにはデータ生成、学習、評価の手順がある。READMEによれば実験用の画面データは非公開で、記事の数値を厳密には再現できない。公開サンプルのCPUスモークテストは小さなランダムモデルを使い、精度評価には使えない。学習コードはMITだが、d1-2BとそのアダプターはLFM Open License v1.0の商用利用制限が適用される。著者は難しい多段階課題で24件中5件の完了を報告し、未完了でも完了と判断する問題を挙げている。性能値は著者報告。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者の技術記事 https://www.sahilmahendrakar.com/writings/kinglet
公式学習コード・README https://github.com/sahilmahendrakar/kinglet-training
モデルカード https://huggingface.co/sahilmahendrakar/Kinglet-2B
OpenDive公式README https://github.com/sahilmahendrakar/opendive

## 変更履歴

- 2026-12-23: 初回登録
