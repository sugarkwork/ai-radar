---
name: "Settling an argument about MiniMax H3 quants with a number"
genre: "video-gen"
url: "https://www.gavmor.com/regular-labs/2026-09-17-h3-quant-conditioning-fidelity.html"
published: "2026-09-17"
flags: ["unverified"]
risk_notes: "記事のベンチマークと結論は著者の報告で、第三者による再現は未確認。記事の手順は掲載するが、別環境での実用性・再現性は未確認。"
type: "article"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/superfang119/status/2121176356373602472"]
fetched_at: "2026-12-10T15:24:22.571175+00:00"
---

# Settling an argument about MiniMax H3 quants with a number

## テーマ

- MiniMax H3のBF16、INT8 ConvRot、NVFP4 AWQ、INT4 ConvRotテキストエンコーダーについて、条件付けテンソルの差と生成動画への影響を比較し、速度・ファイルサイズも評価する記事。

## 著者の主張

- 著者は、同一の6プロンプトを各エンコーダーで処理し、BF16出力とcosine distanceおよびrelative L2で比較した。さらに、長い属性列挙プロンプトを832×480・124フレームで各エンコーダー2 seedずつ生成し、seed間の画素差を基準に出力差を比較したと報告している。記事の報告値では、平均relative L2はINT8 0.0038、NVFP4 0.0097、INT4 0.0663。生成時間はNVFP4 74秒、INT4 80秒、INT8 88秒、BF16 103秒。著者はこの条件ではエンコーダー間の画素差がseed間の差より小さく、選択は速度と容量を基準にできると結論している。

## 裏取り・注意点

- 公式Comfy-Org配布ページでNVFP4 AWQとINT8 ConvRotのテキストエンコーダー、および各ファイルの15.7 GB・27.1 GBというサイズを確認した。公式配布ページはComfyUI向けの再パッケージであること、配置先をmodels/text_encoders/とすることも記載している。測定値・出力の評価・推奨は記事著者の報告として扱い、公式資料が保証する機能や独立実測とは区別する。著者自身も画素比較は1プロンプト・2 seedであり、あらゆるプロンプトで差が見えないことを示すものではないと記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://www.gavmor.com/regular-labs/2026-09-17-h3-quant-conditioning-fidelity.html
公式Comfy-Orgモデル配布ページ: https://huggingface.co/Comfy-Org/MiniMax-H3
公式テキストエンコーダーファイル一覧: https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/text_encoders

## 変更履歴

- 2026-12-10: 初回登録
