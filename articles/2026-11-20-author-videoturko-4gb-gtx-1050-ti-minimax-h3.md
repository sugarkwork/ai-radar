---
name: "VideoTurkoの解説：4GB GTX 1050 TiでMiniMax H3動画を生成するメモリパッチと計測記録"
genre: "article"
url: "https://make-profit.net/2026/11/20/genai-lab-112-videoturko-minimax-h3-on-4gb-gtx-1050-ti-stable-diffusion-cpp-memory-patches-hyperflow-flash-13-7b-q4-k-m-gguf-209-frames-8-7s-640x384-57-minutes-vram-3777mib-byte-identical-gates-licens/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "記事執筆者は実機で検証していない。記事が紹介する作者の記録では、無改造版とのバイト一致が確認されたのは56・141フレームで、158〜209フレームには同じ条件・バイナリでの実行記録のみ。また配布元READMEはクリーン環境でのインストール通し試験が未了としている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2123777007511302573"]
fetched_at: "2026-12-26T01:01:29.748936+00:00"
---

# VideoTurkoの解説：4GB GTX 1050 TiでMiniMax H3動画を生成するメモリパッチと計測記録

## テーマ

- VideoTurkoを使い、4GBのGTX 1050 Ti上でMiniMax H3系動画生成を行うためのメモリパッチ、設定、作者の計測記録を紹介する記事。対象モデルは33Bの基盤モデルそのものではなく、HyperFlow Flash 13.7B Q4_K_M GGUFと別途読み込む32B Qwen3-VLテキストエンコーダ。

## 著者の主張

- 記事が紹介するVideoTurko作者の記録では、640×384・24fps・6 step・cfg 1の設定で、GTX 1050 Ti 4GB上で最大209フレーム（約8.7秒）を生成し、VRAMピークは3,777MiB、所要時間は約57分。パッチは既定でOFFとされ、潜在を保存して別プロセスで非タイルVAE復号を行う手順も説明されている。無改造版とのバイト一致は56・141フレームで確認したとされ、158〜209フレームについては無改造版が同GPUで動かないため、同条件・同バイナリでの実行記録として区別されている。記事はこれらを作者の記録として紹介し、記事執筆者自身は実機未検証としている。

## 裏取り・注意点

- 記事の公開ページには2026年11月20日の日付が表示され、11月30日の更新日も併記されている。記事は配布元GitHubのREADMEおよびdocs内の計測・パッチ・品質ゲート・ライセンス資料を出典として示す。配布元READMEも、4GB GTX 1050 Tiで最大209フレームを掲げる一方、クリーン環境でのインストール通し試験は未了と明記している。したがって数値は作者の報告として扱い、他の4GB GPUへの一般化や未確認の動作保証とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://make-profit.net/2026/11/20/genai-lab-112-videoturko-minimax-h3-on-4gb-gtx-1050-ti-stable-diffusion-cpp-memory-patches-hyperflow-flash-13-7b-q4-k-m-gguf-209-frames-8-7s-640x384-57-minutes-vram-3777mib-byte-identical-gates-licens/
配布元VideoTurkoリポジトリ: https://github.com/alexturkey/VideoTurko

## 変更履歴

- 2026-12-26: 初回登録
