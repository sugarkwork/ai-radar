---
name: "Muse Glimmer 1.5 30B Unbound GGUF"
genre: "coding-agent"
url: "https://huggingface.co/nokeepai/Muse-Glimmer-1.5-30B-Unbound-GGUF"
model: "nokeepai/Muse-Glimmer-1.5-30B-Unbound-GGUF"
license: "apache-2.0"
downloads: 0
likes: 12
created: "2026-12-21"
updated: "2026-12-21"
flags: ["malicious", "unverified"]
risk_notes: "配布ページは、このUnbound版が有害・機微な依頼にも直接回答し、元のMeta版が拒否する依頼にも応じると明記。 配布者は「有害な指示に従う」と説明し、安全調整を加えていないとしています。利用者向けに公開する場合は独自のモデレーションが必要との注意もあります。性能・安全性の記述は開発元または配布者の報告であり、独立検証ではありません。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2135139779385905411"]
fetched_at: "2026-12-22T01:41:36Z"
---

# Muse Glimmer 1.5 30B Unbound GGUF

## 出来ること

- 配布者は、MetaのMuse Glimmer 1.5をベースにした30BのGGUFモデルとして公開し、llama.cpp、LM Studio、Ollamaなどでのローカル利用を案内しています。元モデルの公式カードは、テキスト・画像・動画入力とテキスト出力、エージェント作業やコーディング用途を説明しています。これらはモデル提供者側の説明で、独立した性能確認ではありません。

## 目的・背景

- 配布者は、BF16重みから作成したUnbound版で、安全調整を戻していないと説明しています。Q4_K_Mなど複数の量子化を公開し、利用者がローカル推論に使うことを想定しています。

## 収録ファイル

- 配布ページにはQ8_0、Q6_K、Q4_K_M、IQ系などのGGUF量子化、画像用mmproj、DFlash-2 drafterが掲載されています。サイズやファイル構成は配布ページの一覧を参照してください。

## 実行条件

- 配布者のQuick Startはllama.cppのllama-serverを使い、Q4_K_Mモデル、BF16 mmproj、DFlash-2 Q4_0 drafterで起動する例を掲載しています。推奨構成として24 GB VRAMと記載がありますが、実機での動作は未確認です。公式Muse Glimmer 1.5資料は、量子化推論でフル精度版との差が生じる場合があること、対応ハードウェアや実行エンジンに条件があることを説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのQuick Start例：
```sh
llama-server \
  -m Muse-Glimmer-1.5-30B-Unbound-Q4_K_M.gguf \
  --mmproj mmproj-Muse-Glimmer-1.5-30B-Unbound-BF16.gguf \
  --spec-type draft-dflash2 \
  -md dflash-Muse-Glimmer-1.5-30B-Q4_0.gguf \
  --jinja -ngl 99 -fa on -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 64 \
  --port 8080
```
ファイル名とコマンドは配布者掲載の例です。実用・再現性は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
