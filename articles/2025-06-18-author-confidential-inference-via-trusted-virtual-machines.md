---
name: "Confidential Inference via Trusted Virtual Machines"
genre: "article"
url: "https://www.anthropic.com/research/confidential-inference-trusted-vms"
published: "2025-06-18"
flags: ["unverified"]
risk_notes: "Anthropicは本稿を研究初期の設計スケッチと説明しており、具体的な製品機能や提供時期は確定していない。また、アクセラレーターとの暗号化メモリー共有などに未解決の課題があると記載。設計の実用性や独立した安全性評価は確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:42.706165+00:00"
---

# Confidential Inference via Trusted Virtual Machines

## テーマ

- 信頼実行環境（TEE）を用いて、AI推論中のユーザーデータとモデル重みの機密性を守る設計構想。

## 著者の主張

- Anthropicは、推論サーバーの一部を信頼された環境内の小さなモデルローダーとして構成し、暗号化データの復号、アクセラレーターへの送信、結果の暗号化を担わせる案を説明している。ローダーが実行するコードを署名済みのものに限定し、TPMを基点としたアテステーションを鍵サーバーが検証する構成も紹介している。これはAnthropicが説明する設計と狙いであり、独立実測による保証ではない。

## 裏取り・注意点

- 記事本文と掲載日をAnthropicの一次資料で確認。記事ではAPIサーバーの安全性は範囲外とされ、アクセラレーターが機密計算を十分にサポートしていない点や、ホスト・ハイパーバイザーの安全性を計算事業者に依存する点なども説明されている。実装済み機能や実環境での効果は本資料から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic Engineering, “Confidential Inference via Trusted Virtual Machines” — https://www.anthropic.com/research/confidential-inference-trusted-vms

## 変更履歴

- 2026-12-24: 初回登録
