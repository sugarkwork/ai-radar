---
name: "Meta Muse Glimmer 1.5 30Bの性能比較・GGUF構成とローカル実行条件"
genre: "article"
url: "https://x.com/Phantom_202601/status/2134772217074590173"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "掲載内容は記事に記載された情報と検証計画の紹介。作者の実機検証結果は本記事にはなく、実用性・再現性は未確認。比較値やGGUFのメモリ推奨は記事中でMetaおよびUnslothの公表値として扱われている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134772217074590173"]
fetched_at: "2026-12-22T09:11:47.765926+00:00"
---

# Meta Muse Glimmer 1.5 30Bの性能比較・GGUF構成とローカル実行条件

## テーマ

- Meta Muse Glimmer 1.5 30Bの公表ベンチマーク比較、ローカル実行向けのメモリ情報、Unsloth GGUFの構成、llama.cppの対応状況と、著者がRTX 5060 Ti 16GB×2で試す予定の条件をまとめた記事。

## 著者の主張

- 著者は、Meta公表値としてGlimmer 1.0と1.5およびQwen4-35B-A3Bの比較を掲載し、Unsloth公表値としてGGUF各形式のサイズ・推奨メモリを紹介している。また、llama.cppの画像・動画対応PRがmasterにマージされたと記載。RTX 5060 Ti 16GB×2での実測は続報予定としており、記事内の性能比較を著者自身の実測結果とはしていない。

## 裏取り・注意点

- 記事本文には起動コマンド一式ではなく、GGUFの選択、メモリ目安、文脈長、対応状況と試験条件が記載されている。性能値は記事中でMetaまたはUnslothの公表値として示され、著者の独立実測ではない。記事には公開日として2026年12月21日が表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者記事: https://make-profit.net/2026/12/21/genai-lab-242-meta-muse-glimmer-1-5-30b-dec-18-apache-2-0-dense-30b-vision-video-1m-context-local-agent-coding-gguf-ud-q4-k-xl-15-7gb-nvfp4-16-4gb-dflash-drafter-1-88gb-llama-cpp-35153-merged-deepswe/
元投稿: https://x.com/Phantom_202601/status/2134772217074590173

## 変更履歴

- 2026-12-22: 初回登録
