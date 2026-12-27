---
name: "Google AI ProのColab GPU枠をMuse・Antigravityから使う3D・動画制作記録"
genre: "article"
url: "https://x.com/i/article/2129107460640096256"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "Muse経由での一連の操作や記事中のGPU使用・消費量は著者の報告で、独立した動作確認はない。Museの構成により追加設定が必要な場合がある。Google公式資料ではGoogle AI Proに月200 CCUが付く一方、GPUの種類・割当は利用可能状況に左右され、特定GPUは保証されない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tetumemo/status/2131967354158604475"]
fetched_at: "2026-12-27T05:27:04.680201+00:00"
---

# Google AI ProのColab GPU枠をMuse・Antigravityから使う3D・動画制作記録

## テーマ

- Google Colab CLIでリモートのGPUランタイムを使い、MuseやAntigravityからBlenderの3D描画・動画制作を進める方法と作例を紹介する記事。

## 著者の主張

- 著者は、スマートフォンからMuseに指示し、Colab側で描画を行って成果物を回収し、ランタイムを返却できたと報告している。PLATEAUのデータを使った清水寺などの3D映像制作例と、Skills・手順書を掲載。これらの作例、所要時間、GPU名、消費CCUは著者の報告であり、独立実測ではない。

## 裏取り・注意点

- Google公式資料によると、Colab CLIはローカルの端末からリモートランタイムを使い、GPU/TPUの指定、コード実行、成果物の取得、ログ保存、停止ができる。公式の例では colab new、colab exec、colab download、colab stop などを使用する。Google AI ProのColab特典は月200 CCU。ランタイムの種類やGPU利用可否は需要などで変動し、特定ハードウェアは保証されない。記事にあるMuse経由の操作結果は著者の報告で、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://tetumemo.m-newsletter.com/posts/google-ai-pro-gpu-3d-aerial-photography
Google Colab CLI公式解説: https://developers.googleblog.com/en/introducing-the-google-colab-cli/
Google AI ProのColab特典: https://support.google.com/googleone/answer/14534406?hl=en-TZ
Colabのリソース制約・可用性: https://research.google.com/colaboratory/faq.html?hl=en

## 変更履歴

- 2026-12-27: 初回登録
