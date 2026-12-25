---
name: "PAN 2をComfyUIでネイティブ実行する手順と設定"
genre: "article"
url: "https://comfyui-wiki.com/en/news/2026-11-16-pan2-native-comfyui"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "RTX 5090での速度やメモリ削減などの数値は記事とPR投稿者の報告であり、独立した実測としては確認していない。記事は非公式のコミュニティWiki。記事本文には後日追加されたFastPAN2情報も含まれるため、PAN 2本体の手順と区別する。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123682843134169215"]
fetched_at: "2026-12-25T16:43:19.476217+00:00"
---

# PAN 2をComfyUIでネイティブ実行する手順と設定

## テーマ

- PAN 2をComfyUIコア機能で読み込み、テキストから動画、または画像から動画を生成する構成と設定を紹介する記事。

## 著者の主張

- 記事は、PAN 2が標準のUNETLoaderとpan2型CLIPLoaderで読み込め、画像から動画にはWan22ImageToVideoLatentを使えると説明する。基本構成はUNETLoader → CLIPLoader（pan2）→ CLIPTextEncode、画像入力時はWan22ImageToVideoLatentを加え、KSampler → VAEDecode → CreateVideoへ接続する。記事記載の既定値は50 steps、euler/simple、CFG 2.5、24 fps、shift 9。構造化JSON形式のプロンプトが必要で、シーン、出来事、対象、照明、視点、スタイルの項目を記述するよう案内している。

## 裏取り・注意点

- ComfyUI公式リポジトリのPR #17755は2026-11-15にマージされ、PAN2対応、pan2型テキストエンコーダー、既存Wan22ImageToVideoLatentによる画像から動画への条件付け、および既定設定を記載している。PR投稿者はRTX 5090での速度、同一seedの目視比較、メモリ削減も報告しているが、これらは投稿者の検証報告であり独立実測ではない。記事は非公式Wikiで、記事中の性能数値も独立検証済みとは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://comfyui-wiki.com/en/news/2026-11-16-pan2-native-comfyui
ComfyUI公式PR: https://github.com/Comfy-Org/ComfyUI/pull/17755

## 変更履歴

- 2026-12-25: 初回登録
