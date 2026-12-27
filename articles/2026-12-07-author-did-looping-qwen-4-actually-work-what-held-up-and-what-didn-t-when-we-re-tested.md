---
name: "Did Looping Qwen 4 Actually Work? What Held Up (and What Didn’t) When We Re-Tested Properly"
genre: "article"
url: "https://blog.tiltastech.com/projects/looped-qwen4-controlled-reanalysis/"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2131893203729285593"]
fetched_at: "2026-12-27T07:46:18.669455+00:00"
---

# Did Looping Qwen 4 Actually Work? What Held Up (and What Didn’t) When We Re-Tested Properly

## テーマ

- Qwen4-35B-A3Bの中間層を複数回通すループアダプターについて、著者が初期評価を見直し、学習方法とベンチマーク手順を改訂して8種類の評価を報告した記事。記事にはアダプターの構成、学習データ選定、評価用のラップアッププロンプト、複数シードでの比較、vLLMおよびApple Silicon向け利用手順がある。

## 著者の主張

- 著者の改訂評価では、ベースモデルの重みと層内LoRAを変更せず、5つのブリッジからなる24.4 MBのアダプターを使う。中間層を再利用し、3パス設定で構造化計画やバグ修正の思考トークンを減らし、実行時間も短縮したと報告する一方、全般的な精度はベースモデルと統計的に同程度としている。これらは記事の著者による実験報告であり、記事内では初期のLiveCodeBench精度向上の一部が単回評価のばらつきとトークン上限による打ち切りに起因したと訂正している。

## 裏取り・注意点

- 記事自体が設計・学習・評価の手順を記した一次資料。著者は複数の独立研究者による再評価にも言及するが、この掲載内容では記事内の主張と独立した実機検証を混同しない。評価結果は著者の記載として扱い、異なる実行環境やタスクでの再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Jason Titus, “Did Looping Qwen 4 Actually Work? What Held Up (and What Didn’t) When We Re-Tested Properly” — https://blog.tiltastech.com/projects/looped-qwen4-controlled-reanalysis/

## 変更履歴

- 2026-12-27: 初回登録
