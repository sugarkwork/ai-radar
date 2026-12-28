---
name: "Z-Image Turboの絵が崩れるときに見直す設定"
genre: "image-gen"
url: "https://note.com/iolite377/n/n34c64f9e89c2"
published: "2026-12-27"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/loyal_salvia269/status/2137389284084912224"]
fetched_at: "2026-12-28T07:31:27.757819+00:00"
---

# Z-Image Turboの絵が崩れるときに見直す設定

## テーマ

- ComfyUIでZ-Image Turboを使う際、SDXL向け設定を流用して画像が崩れた場合に見直す項目と手順を解説する記事。CFG、スケジューラー、サンプラー、ステップ数を扱う。

## 著者の主張

- 著者は自身の比較では、CFG 1・simple・res_multistep・8ステップを基本設定として案内し、同じシードで再生成して見比べる手順を示している。公式テンプレートを開いてプロンプトだけ移す方法や、設定が混ざらないようワークフローを別ファイルで保存する方法も紹介。CFGやkarras、ステップ数による画像の変化、生成時間の数値は著者が記載した検証結果であり、独立した実測として確認されたものではない。

## 裏取り・注意点

- 記事は2026-12-27公開。記事内には、まずCFGを1にし、スケジューラーをsimple、サンプラーをres_multistep、ステップを8にして、同じシードで再生成する具体的手順がある。ComfyUI公式資料にもZ-Image Turboのワークフローとモデル配置先の説明がある。一方、崩れ方の頻度や速度の比較は記事の著者による報告で、記事自身も試したプロンプトが写真風・アニメ風の2種類であること、GPUやLoRAなど未検証の条件があることを記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://note.com/iolite377/n/n34c64f9e89c2
ComfyUI公式Z-Image Turbo資料: https://docs.comfy.org/zh/tutorials/image/z-image/z-image-turbo

## 変更履歴

- 2026-12-28: 初回登録
