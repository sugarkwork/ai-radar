---
name: "Inkling-2-Mini LookAtMyQuant 8.9GB"
genre: "model-serving"
url: "https://huggingface.co/shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-8.9GB"
model: "shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-8.9GB"
license: "不明"
downloads: 8216
likes: 24
created: "2026-11-21"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "ライセンスは配布ページで確認できず、継承元モデルの利用条件もこの確認範囲では確定できない。対応言語の具体的な一覧と日本語対応も確認できていない。評価値は配布者による報告で、独立実測ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124358896181784995"]
fetched_at: "2026-12-26T21:12:37Z"
---

# Inkling-2-Mini LookAtMyQuant 8.9GB

## 出来ること

- Inkling-2-Miniを8.849 GBの量子化チェックポイントとして利用できる。モデルカードにはApple Silicon上のMLXとNVIDIA CUDA向けの起動例が掲載されている。

## 目的・背景

- 配布者は、元のInkling-2-Mini（26.4Bパラメータ、うち5.4Bが48回の論理層訪問で活性化するMoE）をLookAtMyQuant v4で量子化したものと説明している。モデルカード記載ではテキスト重みが8.849 GB、2.72 bits/parameter。評価結果は配布者の報告であり、独立に再測定したものではない。

## 収録ファイル

- モデルカードによると、量子化テキスト重み8.849 GBに加え、未変更のBF16ビジョンタワー636.6 MBを含み、合計サイズは9.485 GB。

## 実行条件

- カード記載の方法ではMLX LMを使い、`mlx_lm.chat --model "shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-8.9GB"`でチャットを開始できる。Apple SiliconではLookAtMyQuant CLIの実行例も掲載。NVIDIAではCUDA依存関係を導入し、LookAtMyQuant 0.8.7以降を使うよう案内されている。必要メモリ量や全環境での互換性は配布ページの記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Apple Siliconでは作者のGitHubリポジトリをインストールし、`lamq generate shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-8.9GB --drafter shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-drafter -p "What is 17 times 23? Show the steps." --max-tokens 512 --stats`の形式で実行する例がある。NVIDIAではCUDA extrasを導入し、`lamq generate shinmegamiboson/Inkling-2-Mini-LookAtMyQuant-8.9GB --device cuda -p "What is 17 times 23? Show the steps." --max-tokens 512 --stats`とする例がある。

## 変更履歴

- 2026-12-26: 初回登録
