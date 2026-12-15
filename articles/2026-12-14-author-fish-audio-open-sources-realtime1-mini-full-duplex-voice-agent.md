---
name: "Fish Audio Open-Sources Realtime1-Mini: Full-Duplex Voice Agent"
genre: "article"
url: "https://fish.audio/blog/fish-audio-realtime1-mini/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "unverified。記事記載のベンチマーク値や性能、説明された機能はFish Audioによる報告で、独立に再現・実測していない。日本語を含む10言語の評価対象はATDのターン検出であり、Realtime1-Mini全体の日本語対応・評価を示すものではない。公式製品ページでは日本語の通話は評価されていないとされる。"
type: "article"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2132600932290695618"]
fetched_at: "2026-12-15T11:41:48.201961+00:00"
---

# Fish Audio Open-Sources Realtime1-Mini: Full-Duplex Voice Agent

## テーマ

- Fish AudioのRealtime1-Miniと、ストリーミング音声のターン検出モデルFish Audio ATDを紹介する公式技術記事。

## 著者の主張

- Fish Audioによると、Realtime1-Mini-Thinkerは音声を中間の文字起こしなしで処理し、回答またはツール呼び出しを生成する。ATDは320msごとの音声チャンクと再生状態を使って会話状態を判定する。記事は、両モデルの構成、学習、サービング方式、および社内・外部ベンチマークでの結果を報告している。これらの機能・結果は記事執筆者の説明・報告として扱う。

## 裏取り・注意点

- 記事本文を技術情報の出典として確認した。記事にはモデル構成やターン検出の動作説明があるが、この記事だけから独立した再現・実機動作を確認したことにはならない。10言語の評価はATDについての記述で、日本語を含む。公式製品ページはRealtime1-Miniの日本語通話について、設定は可能だが評価されていないとしている。したがって、ATDの言語評価をモデル全体の日本語性能に拡張して解釈できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: ATDのターン検出は日本語を含む10言語で評価されたと記事に記載。Realtime1-Mini全体の日本語通話は公式製品ページで未評価とされる。（出典: https://fish.audio/blog/fish-audio-realtime1-mini/）

## 出典

- Fish Audio公式記事: https://fish.audio/blog/fish-audio-realtime1-mini/ 。日本語通話の評価状況: https://fish.audio/realtime1-mini/ 。

## 変更履歴

- 2026-12-15: 初回登録
