---
name: "You Can Move Weight Edits from a Tiny LLM to Models up to 64× Bigger"
genre: "article"
url: "https://kohsukeide.github.io/blog/posts/weight-edit-files/"
published: "2026-12-01"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2130923984547889325"]
fetched_at: "2026-12-28T04:20:55.958404+00:00"
---

# You Can Move Weight Edits from a Tiny LLM to Models up to 64× Bigger

## テーマ

- 小型言語モデルに加えた編集を、大型モデルへ移す二つの方法を解説する記事。rotation editは隠れ状態の変化をモデル間で回転写像し、最小二乗法で大型モデルの重みに書き込む。next-token diffは編集前後の予測確率の差を記録し、大型モデル自身の予測をその差分に沿って短時間学習させる。

## 著者の主張

- 著者らは、Qwen系などを使った実験で、rotation editは勾配更新なしで最大64倍のモデルへ編集を移せたと報告。next-token diffではトークナイザーやモデル系列をまたぐ転送例も示し、差分をプレーンテキスト上で確認できるとしている。記事には実験条件と数値が記載されているが、これらは著者らの報告であり、独立した再現確認を意味しない。

## 裏取り・注意点

- 記事内にrotation editの記録・回転・重み書き込みの手順、およびnext-token diffの作成・学習手順と設定が掲載されている。著者ら自身も制約を記載しており、rotation editはモデルによって転送に失敗し、別タスクの性能を損なう場合がある。next-token diffには短時間の学習が必要。記事の実験結果や一般化の範囲は未確認（unverified）で、実用性・再現性も独立には確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kohsuke Ideほか「You Can Move Weight Edits from a Tiny LLM to Models up to 64× Bigger」本文（2026年12月）。手順・設定・制約は記事内のrotation editおよびnext-token diff各節を参照。記事が紹介するQwen3.5-27Bと9Bの重み対応データは別のHugging Face datasetページに掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
