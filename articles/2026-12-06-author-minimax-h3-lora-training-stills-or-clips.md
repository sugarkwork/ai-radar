---
name: "MiniMax H3 LoRA Training: Stills or Clips"
genre: "article"
url: "https://www.omnichar.org/lora-training/minimax-h3"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "投稿は「TEをCPUに逃がせば16GBでも回る」と述べるが、記事は16GB GPUでの実行を否定し、24GBを最低ラインとしている。記事中にはT4（15GB）の実測値も掲載されており、投稿の条件と記事の説明・測定値の関係は確定できない。投稿の16GB主張は確認済み事実として扱わない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/sep_is_heim/status/2130050559906583004"]
fetched_at: "2027-01-02T06:50:51.330540+00:00"
---

# MiniMax H3 LoRA Training: Stills or Clips

## テーマ

- OmniChar StudioでMiniMax H3向けLoRAをローカル学習する手順。静止画で外観を学習する方法と、短いクリップで動きも学習する方法を扱う。

## 著者の主張

- OmniCharチームは、Trainerでデータセットを読み込み、各素材にキャプションを用意し、Rank 16・Alpha 16・学習率1e-4・バッチサイズ1などを設定して学習する流れを案内している。Clip lengthを空欄にすると静止画、値を設定するとクリップ学習になると説明。記事は24GB GPUを最低ラインとし、16GB GPUでは実行できないと述べる。これらは記事の説明であり、独立した再現確認ではない。

## 裏取り・注意点

- 記事自体が具体的な手順の一次資料。記事には複数GPUのVRAM・速度測定値も記載されているが、独立実測としては確認していない。X投稿の「TEをCPUに逃がせば16GBでも回る」という主張は記事の説明と食い違うため、確認済み情報として採用しない。記事本文は「Updated 6 December 2026」と表示。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OmniChar公式記事「MiniMax H3 LoRA Training: Stills or Clips」: https://www.omnichar.org/lora-training/minimax-h3

## 変更履歴

- 2027-01-02: 初回登録
