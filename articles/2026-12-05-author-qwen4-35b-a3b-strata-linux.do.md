---
name: "Qwen4-35B-A3BをStrataでローカル実行する手順（Linux.do）"
genre: "model-serving"
url: "https://linux.do/t/topic/3304850"
published: "2026-12-05"
flags: ["unverified"]
risk_notes: "記事の手順は投稿者による記述で、こちらでは実用性・再現性を独立確認していない。8GB VRAM構成での対応や速度なども投稿者の説明・報告であり、一般的な動作保証や独立実測としては確認できていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135184794292228453"]
fetched_at: "2026-12-22T05:58:41.236775+00:00"
---

# Qwen4-35B-A3BをStrataでローカル実行する手順（Linux.do）

## テーマ

- Qwen4-35B-A3Bを量子化し、Strata推論エンジンでWindows PC上にローカル実行するための投稿者作成ガイド。記事はWindows向けとし、Linuxは参考可能、macOSは別途支援を推奨すると説明している。

## 著者の主張

- 投稿者は、32GB RAMと8GB VRAMの構成ではUD-Q3_K_L量子化を候補に挙げ、GGUFを変換してStrataのJSON設定と起動用CMDを用意する手順を示す。投稿者は自身の48GB RAM・16GB VRAM構成でUD-IQ4_XSを使ったとしている。また、256KコンテキストでMTP有効時90 tokens/s、無効時60 tokens/sと報告しているが、これは記事内の投稿者報告であり独立測定ではない。

## 裏取り・注意点

- ページには量子化選択表、変換用PowerShellコマンド、推論設定例、起動用CMDスクリプトがある。記事はStrataの特定のCUDA 13向けビルドを案内し、作者自身が50系GPUで動作、40系でも動く見込みと述べている。8GB VRAM構成での再現性、記載された速度、他のGPU・OSでの互換性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：Linux.do「〖12.5〗持续更新ing Qwen4 35B A3B个人本地部署指南（Strata引擎）建议32G+8G」 https://linux.do/t/topic/3304850

## 変更履歴

- 2026-12-22: 初回登録
