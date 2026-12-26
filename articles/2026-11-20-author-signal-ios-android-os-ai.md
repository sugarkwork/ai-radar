---
name: "Signal、iOSとAndroidでOS内AIによる画面読み取りを制限"
genre: "article"
url: "https://www.engadget.com/2323574/signal-now-blocks-screenshots-by-default-to-stymie-ai-agents/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "Signal公式の説明では、AndroidはAIアシスタントによる画面アクセスを検出できる端末に限られ、ファイルシステムや通知経由のアクセスは防げない。記事の効果説明はSignalの説明に基づき、独立した端末検証は行っていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2124087847515013582"]
fetched_at: "2026-12-26T12:13:21.303398+00:00"
---

# Signal、iOSとAndroidでOS内AIによる画面読み取りを制限

## テーマ

- Signalが、モバイルOSに組み込まれたAIエージェントによる画面内容の取得を制限するために導入した画面保護を紹介するニュース記事。

## 著者の主張

- Engadgetは、iOS 27では「Block Siri AI」が初期設定で有効になり、AndroidではAIアシスタントが画面を読もうとした際にSignalの「Screen security」が自動で有効になると報じている。Signalは、これによりOS内AIによる画面キャプチャを制限すると説明している。

## 裏取り・注意点

- Signal公式記事は、iOS 27でスクリーンショットを防ぎ、AndroidではAIアシスタントが画面データを取得しようとしたことを検出した場合に「Screen security」を自動有効化すると説明している。Androidは端末やOS配布元によって検出できない場合があり、ファイルシステム経由など他のアクセス経路も防げない。相手側端末で保護が無効なら、その端末での読み取りも防止できない。ここに記した動作と限界はSignalの説明に基づき、独立した実機検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：Engadget「Signal now blocks screenshots by default to stymie AI agents」。一次資料：Signal公式ブログ「Signal is Serious About Protecting Your Privacy」。

## 変更履歴

- 2026-12-26: 初回登録
