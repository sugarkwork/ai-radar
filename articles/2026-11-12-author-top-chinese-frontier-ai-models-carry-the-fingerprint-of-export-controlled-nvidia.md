---
name: "Top Chinese Frontier AI Models Carry the Fingerprint of Export-Controlled NVIDIA Blackwell GPUs"
genre: "article"
url: "https://unemploymentlabs.com/checkpoint-forensics"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "Blackwellの初期化指紋は、同じGPUで学習したことを支持するが、それ自体では学習に使われたGPU、設置場所、輸出規制違反を証明しない。記事はAMD構成などの代替可能性と、推定に必要な仮定も記載している。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/NFT_Chen/status/2121006978038411448"]
fetched_at: "2026-12-08T17:42:52.880040+00:00"
---

# Top Chinese Frontier AI Models Carry the Fingerprint of Export-Controlled NVIDIA Blackwell GPUs

## テーマ

- 公開されたAIモデルの重みから、重みの初期値を生成したGPUの構成に由来するパターンを調べる「checkpoint forensics」の手法と、著者による調査結果・検証・限界を解説する記事。

## 著者の主張

- Will DePueは、6モデルの重みでNVIDIA Blackwellに対応する初期化パターンを検出したと報告している。DeepSeek-V4-FlashとMiniMax-M3は148 SM、DeepSeek-V4-Pro、Kimi K3/K3.1-Pro、Ling-3.1-flashは152 SMに対応すると説明する。著者は、公開重みから初期値の痕跡を探し、候補のseedとスレッド構成を探索し、探索に使わなかった重みで候補を検証する方法を記述している。さらに、DeepSeek-V3/V4-FlashについてH100とB300、Kimi K3についてGB200での再現確認を行ったと報告し、再現用コードと保存された重みが公開されていると記載する。これらは記事著者の報告であり、この登録で独立に再現した結果ではない。

## 裏取り・注意点

- 記事自身が、手法は公開重みと識別可能な初期化パターンを必要とし、全モデルに適用できないと説明している。初期化に使ったハードウェアの指紋は、その後の学習が同じハードウェア上で行われたことを単独では証明しない。また、記事はAMD MI300Xを148/152ユニットに構成した場合の代替可能性を検討し、DeepSeek-V4-Flashでは数値差を用いてNVIDIAを支持する結果を報告する一方、他の5モデルでは同じ検査でAMD説を決着させていない。著者は、検出結果だけではチップの所在や入手経路、輸出規制違反を確定できないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Will DePue, “Top Chinese Frontier AI Models Carry the Fingerprint of Export-Controlled NVIDIA Blackwell GPUs,” Unemployment Labs, 2026-11-12. https://unemploymentlabs.com/checkpoint-forensics

## 変更履歴

- 2026-12-08: 初回登録
