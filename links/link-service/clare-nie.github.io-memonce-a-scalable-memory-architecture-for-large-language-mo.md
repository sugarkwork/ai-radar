---
name: "MemOnce: A Scalable Memory Architecture for Large Language Models"
genre: "link-service"
url: "https://clare-nie.github.io/MemOnce/"
pricing: "unknown"
pricing_detail: "公式ページに料金の記載なし。"
signup_required: false
flags: ["unverified"]
risk_notes: "1Mトークン時のキャッシュ削減・速度などの性能値は公式ページの著者報告。独立した実測や一般環境での再現性は未確認。"
type: "link"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125862119853953492"]
fetched_at: "2026-12-31T00:00:00Z"
---

# MemOnce: A Scalable Memory Architecture for Large Language Models

## 目的

- 長い文脈を扱う言語モデルで、過去情報の保持に伴うKVキャッシュの負荷を抑えることを目指す研究アーキテクチャ。

## 何ができるか

- 公式ページによると、最終層の隠れ状態の一部を単一のメモリバンクに保持し、入力ごとに関連状態を一度選択して各注意層で再利用し、必要に応じて層別KVキャッシュへ復元する設計。公式ページはQwen3.5-4Bを用いた1Mトークン条件で、アクティブGPUキャッシュ25MB、従来比1,313分の1、prefill 6.9倍、デコードスループット3.5倍と報告している。これらは著者側の評価値で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式ページに料金の記載なし。

## 登録の要否

- プロジェクトページの閲覧に登録は不要。

## 変更履歴

- 2026-12-31: 初回登録
