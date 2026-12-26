---
name: "MiniMax H3 Pro v0.8.1例12とFilmCompによる人物合成・フィルム調整の手順"
genre: "video-gen"
url: "https://make-profit.net/2026/12/16/genai-lab-208-minimax-h3-pro-v0-8-1-dec-15-example-12-composite-santa-back-into-1949-film-filmcomp-0-5-1-same-author-character-swap-shadow-face-detail-prores-sam-3-1-multiplex-tracking-claude-or-qwen3/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "記事は当時のREADMEを整理したものと説明し、著者自身も未実測としている。現行の公式READMEには例12の人物合成とFilmCompの処理・出力手順が記載されているが、記事のv0.8.1時点の各設定や数値、生成結果が再現できることを独立に確認したものではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132948110834118796"]
fetched_at: "2026-12-26T07:35:11.802249+00:00"
---

# MiniMax H3 Pro v0.8.1例12とFilmCompによる人物合成・フィルム調整の手順

## テーマ

- MiniMax H3 Proの例12で生成した人物だけを元の1949年の映像へ合成し、FilmCompでカメラの動き、粒子、黒レベル、ブレを仕上げるワークフローを紹介する。

## 著者の主張

- 著者の整理によると、手順は16区画。元映像を読み込みSAM 3.1 Multiplexで人物を追跡し、マスクとリペイントを確認。Remake Promptで区間ごとのプロンプトを用意し、Temporal Clean Plateで人物のいない背景を作る。地面と影を整え、追跡した頭部・顔を高解像度で再生成して合成し、仕上げマスクを通してFilmCompからProResとH.264を書き出す。作業解像度は既定720pで、メモリに余裕がなければ480pまたは短い区間を試すという。著者はFilmCompについて、カメラ追跡・安定化、フィルム調の黒レベル・柔らかさ・動く粒子の調整を行うノード群と説明し、例の粒子比率などの数値を報告している。これらの数値と効果は著者の説明・報告として扱う。

## 裏取り・注意点

- 公式MiniMax H3 Pro READMEには例12「Composite a character」としてFilmComp、SAM 3.1、H3-Image等を使うワークフローが掲載され、公式FilmComp READMEには人物置換、合成範囲へのモーションブラー・粒子適用、Write Videoによる出力の手順がある。現行READMEの要件や内容は記事のv0.8.1時点と同一とは限らない。記事の手順と記載数値は実機で独立検証されておらず、環境・素材に応じた再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事公開日と記載手順は記事本文で確認。手順・機能の照合先は作者の[MiniMax H3 Pro公式README](https://github.com/bardisty/comfyui-minimax-h3-pro)および[FilmComp公式README](https://github.com/bardisty/comfyui-filmcomp)。

## 変更履歴

- 2026-12-26: 初回登録
