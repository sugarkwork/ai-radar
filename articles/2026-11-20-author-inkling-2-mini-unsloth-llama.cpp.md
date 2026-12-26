---
name: "Inkling 2 MiniをUnsloth・llama.cppでローカル実行するガイド"
genre: "article"
url: "https://unsloth.ai/docs/models/inkling-2-mini"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "冒頭では16GB RAMで実行可能としていますが、同ページの要件表は4-bitを17～18GB、推奨UD-Q4_K_XLを17.6GBと記載しています。長いコンテキスト、画像入力、他アプリの使用でさらにメモリが必要とも記載されているため、16GBでの実行条件はページ内で整合していません。性能・速度の数値はUnslothの記載であり、独立検証は確認していません。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/UnslothAI/status/2123873656069877899"]
fetched_at: "2026-12-26T05:58:54.460913+00:00"
---

# Inkling 2 MiniをUnsloth・llama.cppでローカル実行するガイド

## テーマ

- Thinking Machines LabのInkling 2 MiniをUnsloth Desktopまたはllama.cppでローカル実行するための公式ガイド。GGUFの量子化選択、対応ビルド、ダウンロード、起動設定を案内しています。

## 著者の主張

- Unslothはモデルを26.4B MoE（5.4B active）と説明し、コーディング、エージェント、画像入力用途を挙げています。DeepSWE v1.1の48.2%などのベンチマーク値や、Unsloth Desktopでの最大約1.9倍の推論速度も掲載しています。これらはガイドの著者側による説明です。

## 裏取り・注意点

- ガイドには、Unsloth Desktopでモデルを検索してGGUFを選ぶ手順、およびllama.cppでGGUF・画像プロジェクター・DSpark drafterを指定してローカルサーバーを起動するコマンドがあります。llama.cpp側はlooped-layer supportとper-expert NVFP4 scalesを備えたビルドを使うよう案内しています。必要メモリは本文内で16GBの案内と4-bit 17～18GBの表記が一致せず、長いコンテキストや画像入力では増加するとの注記もあります。ベンチマークや速度の独立実測は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unsloth公式ガイド: https://unsloth.ai/docs/models/inkling-2-mini
公式GGUF配布ページ: https://huggingface.co/unsloth/Inkling-2-Mini-GGUF
公開日はUnsloth公式ブログ一覧の掲載日（2026-11-20）で確認。

## 変更履歴

- 2026-12-26: 初回登録
