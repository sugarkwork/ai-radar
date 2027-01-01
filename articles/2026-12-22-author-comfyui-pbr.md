---
name: "ComfyUI で PBR 素材を立体表示するノード"
genre: "article"
url: "https://vfx-desk.com/articles/yt-qgasnwah1-0"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "記事の手順・機能説明は公式READMEと記事中の紹介動画に基づく。ComfyUI上での実行や性能は独立検証されていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138766840436592642"]
fetched_at: "2027-01-01T07:45:12.577712+00:00"
---

# ComfyUI で PBR 素材を立体表示するノード

## テーマ

- ComfyUI用カスタムノード「PBR Material Preview」で、アルベドなどのPBRマップを球または床に表示し、3Dソフトへ渡す前に見比べる手順を解説する記事。

## 著者の主張

- 記事では、アルベドを接続してワークフローを一度実行するとプレビューが読み込まれ、法線・ラフネス・メタリック・高さ・AO・エミッションは任意で追加できると説明。凹凸が逆に見える場合は normal_format を DirectX に切り替える方法、samples でノイズを調整する方法、image と mask の出力用途も紹介している。記事は高さマップによる実形状の変位、HDRI照明、ブラウザー内パストレーシング等も説明する。

## 裏取り・注意点

- 対象は記事そのもの。公式READMEでPBR Material Previewのカテゴリ、必要マップ、実行手順、マウス操作、normal_formatの調整、image/mask出力とブラウザー/WebGL2要件を確認できる。記事の操作説明はナレッジとして有用だが、実機での動作・性能は未検証。記事内で紹介される機能説明は作者資料に基づくもので、独立した実測結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（2026-12-22公開）と作者の公式GitHub README。

## 変更履歴

- 2027-01-01: 初回登録
