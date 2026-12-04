---
name: "Nemotron 3.5 Bolt ローカル実行ガイド"
genre: "link-inspiration"
url: "https://unsloth.ai/docs/models/nemotron-3.5-bolt"
pricing: "free"
pricing_detail: "ガイドとリンク先のGGUF配布ページは閲覧可能。モデル利用条件は配布ページ記載のopenmdw-1.1ライセンスを参照。"
signup_required: false
flags: ["unverified"]
risk_notes: "投稿の「24GB RAMで動作」はUnslothの目安と概ね一致するが、ガイドは74B-A9Bの短いコンテキストで24～32GB RAMとし、メモリはコンテキストや実行環境で変動、画像・動画入力には追加メモリが必要としている。「top-tier performance」は投稿者の評価で、当該ガイドの記載だけでは独立に確認できない。"
type: "link"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/UnslothAI/status/2110753351545843811"]
fetched_at: "2026-11-29T04:42:36Z"
---

# Nemotron 3.5 Bolt ローカル実行ガイド

## 目的

- NVIDIA Nemotron 3.5 Boltをローカルで実行するためのUnsloth GGUFガイド。

## 何ができるか

- 公式ガイドは74B-A9Bについて、テキスト・画像・動画入力、ツール呼び出し、最大128Kコンテキストを案内している。Unsloth Desktopまたはllama.cppでの実行手順があり、llama.cppではGGUFと画像・動画用のvision projectorを取得し、CLIから推論する例を掲載。短いコンテキスト利用時のメモリ目安は24～32GB RAMで、コンテキストや実行環境により変動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- ガイドおよび配布ページの閲覧は無料。モデル配布ページにはopenmdw-1.1ライセンスの表示がある。

## 登録の要否

- ガイド閲覧に登録は不要。Hugging Faceからの配布物取得や利用時の認証要否は、この確認では判定していない。

## 変更履歴

- 2026-12-04: 初回登録
