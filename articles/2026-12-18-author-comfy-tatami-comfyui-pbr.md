---
name: "Comfy Tatami — ComfyUIでテクスチャからPBRマップを作る手順"
genre: "article"
url: "https://vfx-desk.com/articles/bili-bv16omzzketh"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事と公式資料に記載された手順・機能の実機動作、再現性、処理時間は独立に確認されていない。公式ブログの性能・効果に関する記述は著者側の説明であり、独立実測ではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135271220014989440"]
fetched_at: "2026-12-23T23:47:10.650637+00:00"
---

# Comfy Tatami — ComfyUIでテクスチャからPBRマップを作る手順

## テーマ

- ComfyUI向けのComfy Tatamiを使い、平らなテクスチャ画像からベースカラー、法線、ハイト、ラフネス、アンビエントオクルージョンの5種類のPBRマップを推定する方法を扱う記事。継ぎ目のないテクスチャを生成するノードと、テキストからマテリアルまでのワークフローも紹介している。

## 著者の主張

- 記事は、ComfyUI 0.49.0以降でテンプレートライブラリを最新にし、「Comfy Tatami: Image to Material」または「Comfy Tatami: Text to Material」を読み込む手順を掲載。モデル重みをComfy-Org/Comfy-Tatamiから取得し、テクスチャ画像を読み込むかプロンプトを入力して実行すると説明している。記事が紹介する流れは、対応画像モデルとタイル用ノードで継ぎ目のない画像を作り、Comfy Tatamiで5種類のマップを生成し、保存してゲームエンジンまたはDCCツールへ持ち込むもの。5マップの機能、対応モデル、RTX Sparkで一連の処理が130秒という値は、記事が紹介する公式ブログの説明であり独立実測ではない。記事はメタルネスマップを生成しないこと、平らなテクスチャを前提とすること、2Kで最も性能が出るとの説明も記載している。

## 裏取り・注意点

- Comfy Org公式ブログにはComfyUI 0.49.0以降、テンプレートライブラリでImage to MaterialまたはText to Materialを選び、モデル重みを導入して実行する手順がある。公式モデルカードには必要なモデル・LoRA・embedding・VAEの配置先が記載されている。記事はComfy Desktop 1.3.0以降のTexture Generatorも紹介している。これらの手順や機能の実機動作、再現性、処理時間は未確認。公式READMEはComfyUIの一般的な機能・導入条件を説明するが、Comfy Tatami固有の記述は確認できず、記事の個別仕様の裏付けとしては扱っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://vfx-desk.com/articles/bili-bv16omzzketh
公式ブログ: https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material
公式モデルカード: https://huggingface.co/Comfy-Org/Comfy-Tatami
ComfyUI公式README: https://github.com/Comfy-Org/ComfyUI

## 変更履歴

- 2026-12-23: 初回登録
