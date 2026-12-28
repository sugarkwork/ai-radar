---
name: "〖画像生成AI〗家のPC 8台で、4つのAIに同じ絵を頼んで試してみた｜あなたのPCならどれ？"
genre: "article"
url: "https://note.com/happy_hound3166/n/nfc6b11e5786b"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "測定結果は記事著者による各構成での試行で、独立した再現確認はない。記事では日本語プロンプト、人の画像、文字入り画像、画像編集などは試していないと明記されている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137159727448572293"]
fetched_at: "2026-12-28T07:12:47.924679+00:00"
---

# 〖画像生成AI〗家のPC 8台で、4つのAIに同じ絵を頼んで試してみた｜あなたのPCならどれ？

## テーマ

- 自宅のPC 8台でFLUX.2 Klein 4B、Z-Image-Turbo、SDXL、Stable Diffusion 1.5を同じ道具・プロンプトで比較し、生成時間と完了状況を記録。stable-diffusion.cppを使ってWindowsとNVIDIA GPU環境でFLUX.2 Klein 4Bを起動する手順も紹介している。

## 著者の主張

- 著者は、初回のモデル読み込みを除き、同じプロンプトで続けて生成した3枚の中央値を掲載。記事の測定では、32GBメモリの内蔵グラフィックス搭載ノートでFLUX.2 Klein 4Bが1024×1024を35秒、RTX 5060 Tiで3.6秒。Windowsでは配布ファイルとモデル部品を取得し、指定フォルダへ配置してsd-server.exeを起動、ブラウザ上でモデルを選んで生成する流れを説明している。

## 裏取り・注意点

- 数値と手順は記事内に条件とともに記載された著者の報告であり、独立した実測・再現確認はない。測定時のstable-diffusion.cppはmaster-1307-0a45f1e。記事は日本語の文、人の絵、文字入り画像、画像編集、VRAM 12GB未満のGPUなどを未確認としている。著者は8GBのMacでの失敗と、--vae-tilingを加えた場合の結果も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://note.com/happy_hound3166/n/nfc6b11e5786b

## 変更履歴

- 2026-12-28: 初回登録
