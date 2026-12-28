---
name: "capy-flash v0.21: Muse Glimmer 1.5のKVキャッシュを8-bit keys / 4-bit valuesで量子化"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yusr2u/capyflash_v021_8bit_keys_and_4bit_values_for_muse/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "記事のベンチマークは投稿者による報告で、独立した再測定ではない。公式リリースでも一部の数値は確認できるが、記事にある全比較条件や結果を独立に検証したものではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137432622489866678"]
fetched_at: "2026-12-28T16:17:19.992807+00:00"
---

# capy-flash v0.21: Muse Glimmer 1.5のKVキャッシュを8-bit keys / 4-bit valuesで量子化

## テーマ

- capy-flash v0.21.0におけるMuse Glimmer 1.5のKVキャッシュ量子化。記事は`--kv-dtype k8v4`を紹介し、keysを8-bit、valuesを4-bitにする設定として説明している。

## 著者の主張

- 投稿者は、2枚のRTX 5070 Ti 16 GBでBF16 KVと比較し、1M tokens時の空きVRAMがカードあたり0.2 GiBから3.7 GiBに増加、4リクエストで共有できるコンテキストが800kから2.0M tokensに増加、1M-token promptの読み込みが15分から9分になったと報告。128k promptsのlook-alike detailsは432件中361件を検出し、BF16は360件だったとしている。設定は低精度のため既定で無効と記載。これらは投稿者の報告値。

## 裏取り・注意点

- 公式v0.21.0リリースはMuse Glimmer 1.5で`--kv-dtype k8v4`を使用し、full-context layersのkeysを8-bit、valuesを4-bitにする説明を掲載。1,048,576 tokens時の空きVRAM 3.7 GiB対0.2 GiB、look-alike codes/passwordsの検出361対360も記載している。公式リリースには別のprompt長での読み込み時間も示される。測定は作者側の報告であり、独立再測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Redditの投稿者本人による記事と、ValerioDolci/capy-flashのv0.21.0公式リリースを参照。

## 変更履歴

- 2026-12-28: 初回登録
