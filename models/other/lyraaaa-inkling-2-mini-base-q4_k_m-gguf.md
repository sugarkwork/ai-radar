---
name: "Inkling 2 Mini Base Q4_K_M GGUF"
genre: "other"
url: "https://huggingface.co/lyraaaa/Inkling-2-Mini-Base-Q4_K_M-GGUF"
model: "lyraaaa/Inkling-2-Mini-Base-Q4_K_M-GGUF"
license: "apache-2.0"
downloads: 1381
likes: 2
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "公式モデルカードは元チェックポイントについて32GB以上のVRAMを推奨しているが、このQ4_K_M版固有の必要VRAMや実行性能は配布ページに記載されていない。公式は元モデルに指示追従やチャット動作、組み込みの拒否・安全調整がないと説明し、一般利用者向けや本番環境での直接利用を推奨していない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2132222854502707697"]
fetched_at: "2026-12-26T22:58:22Z"
---

# Inkling 2 Mini Base Q4_K_M GGUF

## 出来ること

- Thinking Machines LabのInkling 2 Mini BaseをQ4_K_M形式に量子化したGGUF配布物。配布者の説明では、チャットテンプレートを使わずプロンプトからテキストを続けるベースモデル。画像入力には別配布のBF16 vision projectorも必要で、2ファイルを同じ場所に置くよう案内されている。

## 目的・背景

- 公式は元モデルを、キャラクターや非アシスタント人格の学習、midtraining・post-training手法の実験、解釈可能性研究、ベースモデルの直接探索向けの研究・fine-tuning用チェックポイントと位置づけている。公式は一般利用者向けや本番環境のチャットアシスタントとしての直接利用を想定していないと説明。配布者は元チェックポイントをQ4_K_Mへ変換したと記載している。

## 収録ファイル

- 配布ページ記載のテキスト用ファイルは `Inkling-2-Mini-Base-Q4_K_M.gguf`（17.5 GB）。画像入力には `mmproj-Inkling-2-Mini-Base-BF16.gguf` も必要とされる。

## 実行条件

- 配布ページは `inkling2_loop` 対応のllama.cppビルドと、LM Studioでraw text completionを選びprompt templateを無効にする方法を案内している。配布者は変換にllama.cppのコミット `2ce91a9` を使用したと記載。公式モデルカードは元チェックポイントについて32GB以上のVRAMを推奨しているが、Q4_K_M版固有の必要VRAMは確認できない。

対応言語: 公式モデルカードの記載は「English, general multilingual support」。個別言語の網羅リストはなく、日本語対応の明示は確認できない。（出典: https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例ではllama.cppで `llama-completion -m Inkling-2-Mini-Base-Q4_K_M.gguf --no-conversation -c 2048 -n 64 -p "The first thing to understand about the Fourier transform is that"` を実行する。LM Studioではraw text completionを選び、prompt templateを無効にするよう案内されている。これは配布者が示した利用例であり、実機動作を独立確認したものではない。

## 変更履歴

- 2026-12-26: 初回登録
