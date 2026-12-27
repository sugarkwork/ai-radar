---
name: "Some weird things about chips: part 1"
genre: "article"
url: "https://promontorylabs.com/blog/chips-1/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "記事が引用するプロファイル、リポジトリ内文書、スナップショットの全てを独立に検証したものではない。特にホスト名からの所在地推定と、他社を含む「十数社」への一般化は記事著者の推論・主張として扱う。輸出規制違反や意図的な偽装を独立に確認したものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2131386837428244513"]
fetched_at: "2026-12-27T16:47:33.747112+00:00"
---

# Some weird things about chips: part 1

## テーマ

- 公開されたGPUプロファイルやリポジトリ内の文書・コードを手掛かりに、「L20D」と記録されたGPUの機種と設置場所を調べる技術調査記事。

## 著者の主張

- 著者は、プロファイルに記録された約287.4 GBのメモリ、compute capability 10.3、148 SMs、およびPCI拡張デバイスIDをNVIDIAの公開情報と照合し、L20DはB300 SXM6だと結論づける。また、Alibaba RTP-LLMのhandoff文書には同一クラスタの144・145番機が各8基のB300を搭載し、機械名のL20DはL20 GPUを意味しないとの記述があると紹介する。UUIDとホスト名、Alibabaのサイトコード情報などからUlanqabとの関連も推定する。これらは記事著者の調査・解釈として記載する。

## 裏取り・注意点

- 記事は、GPUプロファイルの値、PCI ID、リポジトリ内handoff文書とコードコメント、UUIDに結び付くホスト名を調査手掛かりとして具体的に示す。NVIDIAのcompute capability資料も参照先として挙げている。記事中で確認できる引用・記録と、著者の推論（所在地の特定や広範な利用状況の一般化）は分けて読むこと。記事が示す材料だけでは、機材の調達経路、利用主体の意図、輸出規制違反の有無までは確定しない。実用・再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://promontorylabs.com/blog/chips-1/)。記事内の主要な手掛かりとして、[NVIDIA CUDA GPU compute capability資料](https://developer.nvidia.com/cuda-gpus)および、著者がリンクするAlibaba RTP-LLMのhandoff資料・PyTorch profile trace・Atrex kernel agentのコードを参照。

## 変更履歴

- 2026-12-27: 初回登録
