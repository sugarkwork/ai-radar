---
name: "ScarletKc-3.0-Flash-GGUF"
genre: "other"
url: "https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash-GGUF"
model: "ScarletKc/ScarletKc-3.0-Flash-GGUF"
license: "apache-2.0"
downloads: 106065
likes: 26
created: "2026-12-05"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿にある73.12点や他モデルとの順位比較、ダウンロード数の増加、量子化変更による得点差は、確認した配布元ページでは評価条件や比較結果を照合できないため投稿者の報告として扱う。モデルページのダウンロード数は確認日時点の値。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/wquguru/status/2133076600950546650"]
fetched_at: "2026-12-26T07:01:43.918448+00:00"
---

# ScarletKc-3.0-Flash-GGUF

## 出来ること

- Qwen4-35B-A3B系をベースに調整した会話モデルのGGUF量子化版。Q4_K_S、Q4_K_M、Q6_K、分割Q8_0、BF16のファイルが掲載され、Q4_K_Mは配布ページで品質・速度・容量の推奨バランスとして説明されている。llama.cppでのローカル実行例と推論設定、CPUへの一部オフロード方法が案内されている。

## 目的・背景

- 配布者は、ベースモデルから調整したScarletKc-3.0-FlashをGGUF形式で利用できるようにした配布物と説明している。投稿者はScarletKc v2の評価順位やimatrix量子化による得点向上を報告しているが、その比較評価の条件と結果は配布ページ上では確認できない。

## 収録ファイル

- Q4_K_S 34.21 GB、Q4_K_M 35.52 GB、Q6_K 50.60 GB、分割Q8_0 59.08 GB、分割BF16 111.09 GB。画像入力用mmproj-F16 0.90 GBと、任意のMTP-Q8_0 2.01 GBも掲載。配布者によるとQ4_K_S、Q4_K_M、Q6_Kはimatrix較正済み。

## 実行条件

- 配布ページは、qwen4moeアーキテクチャとQwen4のchat templateに対応した新しいllama.cppビルドを要求している。Q4_K_Mの例ではコンテキスト長32768、GPUオフロード指定-ngl 99を使用。配布者は20.5BのPLEテーブルやMoE expertをCPUへオフロードする方法も案内している。必要メモリは実際の構成・設定で変わり、投稿の「小メモリ機器で可」とする範囲はページから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama-server -hf ScarletKc/ScarletKc-3.0-Flash-GGUF:Q4_K_M --jinja -c 32768 -ngl 99`。対話CLIは`llama-cli -hf ScarletKc/ScarletKc-3.0-Flash-GGUF:Q4_K_M`。Thinking設定の例はtemperature 1.0、top-p 0.95、top-k 20。非Thinking（off）はtemperature 0.7、top-p 0.80、top-k 20、presence penalty 1.5。

## 変更履歴

- 2026-12-26: 初回登録
