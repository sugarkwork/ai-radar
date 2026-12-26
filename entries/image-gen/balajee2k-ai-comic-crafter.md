---
name: "ComicCrafter AI"
genre: "image-gen"
url: "https://github.com/Balajee2k/AI-Comic-Crafter"
repo: "Balajee2k/AI-Comic-Crafter"
license: "unknown"
stars: 10
language: "Python"
created: "2025-04-05"
updated: "2026-05-06"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 72632
archived: false
flags: ["unverified"]
risk_notes: "READMEのクイックスタートには `yourusername/ComicCrafter-AI` と異なるディレクトリ名が記載されており、このリポジトリでそのまま実行できるか不明。生成時間やキャラクター一貫性などの性能主張も独立検証されていない。README末尾は途中で切れている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124187584481915139"]
fetched_at: "2026-12-26T15:45:37.432228+00:00"
---

# ComicCrafter AI

## 出来ること

- READMEによると、ストーリーの構成とコマ割り・台詞の作成にGeminiを使い、ClipDropまたはStability AIで各パネル画像を生成する。PNG、PDF、個別パネルでの書き出しに対応すると記載されている。READMEは、単一パネルの編集、影響パネルの検出、変更対象だけの再生成も説明している。これらの機能・効果はREADME上の説明であり、独立した動作確認はない。

## 目的・背景

- ストーリーから漫画を作り、セッション内の文脈を使ってパネル単位で編集するアプリとしてREADMEに紹介されている。READMEはキャラクター一貫性や感情に応じたレイアウトも機能として掲げているが、実用上の効果は未確認。

## 依存関係

- README記載: Python 3.8以上、Gemini APIキー、および画像生成用のClipDrop APIキーまたはStability AI APIキー。`requirements.txt` の個別依存パッケージは提示されたREADME本文から確認できない。

## 実行条件

- READMEの手順は、仮想環境を作成して `pip install -r requirements.txt` を実行し、`.env` に `GOOGLE_API_KEY` と `CLIPDROP_API_KEY` または `STABILITY_API_KEY` を設定、`streamlit run app.py` で起動するというもの。Python 3.8以上が必要と記載。記載されたclone URLとディレクトリ名は対象リポジトリと一致しないため、手順のままの実行可否は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の利用手順: ストーリーを入力（またはSurprise Meを使用）、スタイルとパネル数を選択し、必要ならキャラクター参照画像を追加して生成する。生成後は編集欄で指示を入力し、影響パネルを自動検出させるか手動指定して編集する。

## 変更履歴

- 2026-12-26: 初回登録
