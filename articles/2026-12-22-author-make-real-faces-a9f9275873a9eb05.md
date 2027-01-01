---
name: "Make Real Facesの紹介と導入・表情アニメーション手順"
genre: "article"
url: "https://vfx-desk.com/articles/make-real-faces"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "価格、対応Blender版、機能説明は配布元の商品ページの確認時点の表示。記事で紹介された手順は本記事および配布元の説明に基づき、アドオンの実機動作は独立検証されていない。音声入力の条件として配布元FAQに記載された明瞭な英語以外の対応、日本語音声の対応、記事にあるGNM head modelとGoogle公開モデルとの同一性は確認できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138676707758583931"]
fetched_at: "2027-01-01T08:20:11.781084+00:00"
---

# Make Real Facesの紹介と導入・表情アニメーション手順

## テーマ

- BlenderアドオンMake Real Facesの紹介記事。参照写真を見ながらの顔形状調整、肌・目・ひげの設定、音声や動画からの表情アニメーション、手動修正と書き出しを扱う。

## 著者の主張

- 記事は、アドオンの導入後にSettings → Assetsから頭部モデルと顔の目印データを取得し、Create Characterで顔を作成する手順を説明する。Real Skinを適用してからGenerate facial rigでリグを作り、必要に応じてPerformance capture用ツールを追加する。動画では口元の力が抜け目が開いたフレームを基準にし、プレビュー後に修正してベイクする。口や眉の個別修正にはCorrectionsレイヤーを使える。書き出しはポーズ付き頭部のOBJ、表情チャンネルのJSON、全体を保持する.blendなどと説明している。これらの機能・手順は記事が配布元の商品ページ、FAQ、Documentation、Version Historyの説明として紹介した内容であり、実機での独立検証結果ではない。

## 裏取り・注意点

- 配布元の商品ページで、13領域の顔調整、音声駆動のリップシンク、動画による顔の動きの取り込み、Correctionsレイヤー、編集可能なActionへのベイク、OBJ/JSON/.blendの書き出し、初回ダウンロード時のネット接続、取り込みツールに必要なPython 3.12を確認した。商品ページ表示ではBlender 4.3〜5.3、Cycles/Eevee、GPL、価格$35、12か月のサポート付き。記事は音声取り込みのFAQ条件を明瞭な英語のせりふとして記載している。日本語音声の対応とGNM head modelの出所の同一性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/make-real-faces
配布元商品ページ（JB FX / Superhive）: https://superhivemarket.com/products/make-real-faces

## 変更履歴

- 2027-01-01: 初回登録
